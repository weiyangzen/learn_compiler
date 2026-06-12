# Research: sources/linux/arch/sh/Kbuild

## Purpose
Defines the top-level SuperH architecture subdirectories that always participate in the build and
the optional ones selected by configuration.

## Important APIs/Data Structures
Important lines are `obj-y += kernel/ mm/ boards/`, the optional `math-emu/` and `cchips/hd6446x/`
objects, and the cleaning-only `subdir- += boot` entry.

## Control Flow
Control flow is purely Kbuild driven: the core kernel build always descends into `kernel`, `mm`, and
`boards`, and conditionally descends into `math-emu` or `cchips/hd6446x` when the corresponding
configs are enabled. The `boot` directory is listed only for cleaning, not normal object
compilation.

## Dependencies
Depends on Kconfig symbols such as `CONFIG_SH_FPU_EMU` and `CONFIG_HD6446X_SERIES`. It also depends
on the ordinary kernel build system semantics for `obj-y` and `subdir-`.

## Integration Points
Integration is architectural and coarse-grained: this file is the first build-routing layer for the
SH port. Every listed subtree contributes either runtime code or board setup needed by the rest of
the architecture.

## Risks
The main risk is omission rather than algorithmic failure: if a required subtree is not listed here,
its code simply will not build for SH. The cleaning-only `boot` rule is another subtle point because
it is easy to assume it participates in normal compilation when it does not.

## Test/Build Signals
Build signals are explicit in the Kbuild variables themselves. There are no tests in the file;
successful descent and object production are the validation surface.
