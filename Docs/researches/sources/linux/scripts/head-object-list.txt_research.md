# Research: sources/linux/scripts/head-object-list.txt

## Purpose
This data file lists architecture object files that should be placed at the head of `vmlinux`, preserving compatibility with older `head-y` style ordering.

## Important APIs/Data Structures
The file is a plain newline-delimited list of object paths with comments. Entries include architecture-specific head objects such as `arch/alpha/kernel/head.o`, `arch/arm/kernel/head.o`, PowerPC early objects, S390 head code, and similar entry-point or early boot objects.

## Control Flow
There is no executable control flow. Kbuild or related tooling reads this list as ordering metadata when constructing link inputs for `vmlinux`.

## Dependencies
It depends on listed paths corresponding to real architecture build products. Its comments describe the alternative of using linker script section placement through `__HEAD` and `.head.text`.

## Integration Points
The file integrates with top-level kernel linking rules that need early objects before normal `.text`. It is a compatibility bridge for architectures not fully relying on linker script placement.

## Risks
Stale entries can break links or preserve unnecessary ordering constraints. New architectures or refactors may require list updates. Overusing this list can hide cases that should be modeled in linker scripts instead.

## Test/Build Signals
Signals are successful architecture links, correct entry-point ordering in `vmlinux`, and absence of missing-object errors for listed paths.
