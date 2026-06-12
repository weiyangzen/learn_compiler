# Research: sources/linux/arch/arc/Kbuild

## Purpose
Acts as the ARC root Kbuild manifest for high-level subdirectories.

## Important APIs/Data Structures
- `obj-y += kernel/`: build-system assignment that contributes to object selection, flags, or target generation.
- `obj-y += mm/`: build-system assignment that contributes to object selection, flags, or target generation.
- `obj-y += net/`: build-system assignment that contributes to object selection, flags, or target generation.
- `subdir- += boot`: build-system assignment that contributes to object selection, flags, or target generation.

## Control Flow
The file uses simple assignments rather than code: `obj-y += kernel/`, `mm/`, and `net/` register the subtrees to build, while `subdir- += boot` keeps the boot subtree visible for cleaning without treating it as ordinary linked code.

## Dependencies
- Build-system dependencies are expressed directly through Kbuild variables such as `obj-y += kernel/`, `obj-y += mm/`, `obj-y += net/`, and `subdir- += boot`.

## Integration Points
This file is consumed directly by generic Kbuild when entering the ARC architecture tree.

## Risks
- Build metadata errors can exclude required objects or apply wrong flags without any source-level compiler error pointing at the real cause.
- Configuration-conditioned assignments make regressions easy to miss unless the affected build combinations are exercised explicitly.

## Test/Build Signals
- Build manifest data is explicit in assignments such as `obj-y += kernel/`, `obj-y += mm/`, `obj-y += net/`, and `subdir- += boot`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
