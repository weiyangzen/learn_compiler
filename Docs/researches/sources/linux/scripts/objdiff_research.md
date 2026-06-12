# Research: sources/linux/scripts/objdiff

## Purpose
`objdiff` records and compares stripped object disassemblies to verify that a change did not affect object code.

## Important APIs/Data Structures
Commands are `record <objects-or-dirs>`, `diff [commitA commitB]`, and `clean all|<commit>`. It stores snapshots under `.objdiff/<short-commit>/...`.

## Control Flow
`record` resolves the current short commit, recursively finds `.o` files if directories are passed, strips debug and selected note/bug sections, disassembles, and normalizes addresses. `diff` compares two snapshot directories with `colordiff` or `diff`. `clean` removes snapshots.

## Dependencies
It depends on Bash, Git, `find`, `${CROSS_COMPILE}strip`, `${CROSS_COMPILE}objdump`, `sed`, and diff tooling.

## Integration Points
It is a developer verification helper used around Git checkouts and rebuilds.

## Risks
Snapshot keys are short commits, so repeated records for the same commit overwrite prior data. Address normalization does not make all binary differences semantically irrelevant.

## Test/Build Signals
An empty diff after two records indicates identical normalized disassembly for the recorded object set.
