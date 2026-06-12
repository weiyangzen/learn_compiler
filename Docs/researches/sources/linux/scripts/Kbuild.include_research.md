# Research: sources/linux/scripts/Kbuild.include

## Purpose
`Kbuild.include` provides generic GNU Make helpers used across the Linux build system for path derivation, command-change detection, file generation, dependency handling, command logging, and rebuild explanations.

## Important APIs/data structures
Important macros include `filechk`, `cmd`, `if_changed`, `if_changed_dep`, `if_changed_rule`, `make-cmd`, `depfile`, `dot-target`, `tmp-target`, `read-file`, `delete-on-interrupt`, and comparison helpers such as `test-ge`/`test-lt`. It also defines `build` and `clean` shorthand invocations for recursive Kbuild calls.

## Control flow
Included makefiles define `cmd_*` or `filechk_*` macros, then call these helpers from recipes. `if_changed*` compares prerequisites, saved commands in `.cmd` files, FORCE prerequisites, and missing targets before running commands and saving updated command lines.

## Dependencies
It depends on GNU Make features, shell commands such as `cmp`, `mv`, `trap`, and `test`, plus `scripts/basic/fixdep` for dependency post-processing.

## Integration points
Nearly every Kbuild makefile includes this file. Its `build` and `clean` variables drive recursive descent into object directories.

## Risks
Incorrect quoting or missing FORCE prerequisites can silently prevent rebuilds or over-trigger them. Version-dependent Make behavior is handled, but changes to `.cmd` file syntax can affect large parts of the build.

## Test/build signals
Good signals are stable incremental builds, accurate `V=2` rebuild reasons, `.cmd` file generation, and unchanged generated files preserving timestamps through `filechk`.
