# Arguments to processes

## Problem

How do I run a step of the pipeline with the command line arguments that I want to use?

Bioinformatics pipelines should have reasonable default arguments but ultimately be fully configurable by the user.
We have designed utia-gc/ngs and pipelines built on utia-gc/ngs to make handling command line arguments user-friendly, predictable, and robust.

## Solution

We identified three levels at which configurable process-level arguments should be specified:

1. *Default arguments* -- Arguments built into the pipeline that we find reasonable or deem to be a good starting point.
2. *Dynamic arguments* -- Arguments determined by the pipeline at runtime. For example, a user analyzing an RNA-seq experiment where libraries are a mix of single-end and paired-end reads may want their pipeline run's read counting step to run in single- or paired-end mode depending on the type of library provided.
3. *User arguments* -- Arguments specified by the user.

A key consideration built in to utia-gc/ngs is that arguments at each successive level should add to the arguments of the level above it, and if the same argument is supplied at multiple levels, the lower level should take precedence.
Concretely, the order of precedence is as follows: user > dynamic > default.

To illustrate this idea, consider a process for counting reads within features using a made up tool. 
The following three argument levels are set:

1. Default arguments -- `--ends single --verbose 0`
2. Dynamic arguments -- `--ends paired --stranded 1`
3. User arguments -- `--verbose 2 --feature exon --stranded 0`

utia-gc/ngs solves this collection of arguments so that the arguments that are finally used in the command are: `--ends paired --verbose 2 --stranded 0 --feature exon`.
Here are the arguments that we had after each step of merging:

1. Default -- `--ends single --verbose 0`
2. Dynamic > default -- `--ends paired --verbose 0 --stranded 1`
3. User > dynamic > default -- `--ends paired --verbose 2 --stranded 0 --feature exon`

## Usage