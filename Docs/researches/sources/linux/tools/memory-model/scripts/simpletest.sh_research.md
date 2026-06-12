# Research: sources/linux/tools/memory-model/scripts/simpletest.sh

## Purpose
`simpletest.sh` classifies whether a C litmus test is simple enough for hardware translation by rejecting tests that use locking, RCU, SRCU, or unsupported primitives. It is a filter used before `runlitmus.sh` attempts `jingle7` hardware generation.

## Important APIs/Data Structures
The input is one litmus pathname. The important data is a set of `grep` patterns over the litmus source that identify complex synchronization, such as lock operations and RCU/SRCU constructs.

## Control Flow
It scans the given file for unsupported synchronization patterns. If any pattern matches, it exits nonzero; otherwise it exits zero and permits the caller to proceed with hardware translation.

## Dependencies
Dependencies are POSIX shell utilities, primarily `grep`. It is normally called from `runlitmus.sh` and does not itself invoke herd.

## Integration Points
This script is the hardware-mode gate in `runlitmus.sh`. Its exit status decides whether a C litmus test is translated by `jingle7` or skipped with an explanatory error.

## Risks
The filter is pattern-based and can be either too strict or too permissive as litmus syntax evolves. A zero exit means "no known unsupported pattern found," not that hardware translation is guaranteed to succeed.

## Test/Build Signals
The expected signal is the exit status alone: zero for hardware-translation candidate, nonzero for a test that should be skipped by hardware mode.
