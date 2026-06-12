# Research: sources/linux/scripts/Makefile.clean

## Purpose
`Makefile.clean` implements recursive Kbuild cleanup for a directory.

## Important APIs/data structures
It consumes local Kbuild variables such as `clean-files`, `targets`, `hostprogs`, `userprogs`, `extra-*`, `always-*`, and subdirectory lists. The main command is `cmd_clean`.

## Control flow
The file includes generic helpers and the local Kbuild file, computes subdirectories to visit, builds a filtered list of existing generated files, recurses into subdirectories, and removes generated files with `rm -rf`.

## Dependencies
It depends on local Kbuild declarations being accurate, shell, `printf`, `xargs`, and recursive `scripts/Makefile.clean` invocations.

## Integration points
Top-level clean targets invoke it through the `$(clean)=dir` shorthand from `Kbuild.include`.

## Risks
Incorrect target declarations can leave stale files or remove unintended generated files. The cleanup list is constrained by `no-clean-files` but still depends on Kbuild metadata discipline.

## Test/build signals
Running clean should remove generated targets in the directory and recurse into declared subdirectories without touching source files.
