# Research: sources/linux/tools/debugging/Makefile

## Purpose
This Makefile installs the kernel debugging helper script `kernel-chktaint`.

## Important APIs/Data Structures
Key variables are `PREFIX`, `BINDIR`, `INSTALL`, and `TARGET`. The only target program is `kernel-chktaint`.

## Control Flow
`all` names `kernel-chktaint` as the target but no build recipe is needed because it is a script. `clean` is empty. `install` copies the script to `$(DESTDIR)$(PREFIX)/$(BINDIR)/$(TARGET)` with executable permissions.

## Dependencies
It depends on a POSIX-compatible `install` utility and the script file being present.

## Integration Points
This Makefile hooks the debugging script into kernel tools installation workflows.

## Risks
Because there is no validation recipe, syntax issues in the script are not caught by `make all`. Install paths depend on caller-supplied `DESTDIR`, `PREFIX`, and `BINDIR`.

## Test/Build Signals
`make -C tools/debugging install DESTDIR=...` should place an executable `kernel-chktaint` under the requested tree. Running the script is the real functional check.
