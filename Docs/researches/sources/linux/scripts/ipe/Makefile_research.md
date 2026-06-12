# Research: sources/linux/scripts/ipe/Makefile

## Purpose
This Kbuild makefile enters the IPE policy generator subdirectory.

## Important APIs/Data Structures
The only build variable is `subdir-y := polgen`, telling Kbuild to descend into `scripts/ipe/polgen`.

## Control Flow
There is no executable logic. During the scripts build traversal, Kbuild processes the `polgen` subdirectory.

## Dependencies
It depends on Kbuild's `subdir-y` semantics and the existence of the `polgen` child directory and makefile.

## Integration Points
This file connects top-level script builds to the IPE boot policy generator host program defined under `scripts/ipe/polgen`.

## Risks
If `subdir-y` is removed or renamed, `polgen` will no longer be built through this path. The file has no conditional logic, so all gating is expected elsewhere.

## Test/Build Signals
Signals are Kbuild visiting `scripts/ipe/polgen` and building the `polgen` host tool when scripts are built.
