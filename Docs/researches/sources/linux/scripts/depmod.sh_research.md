# Research: sources/linux/scripts/depmod.sh

## Purpose
This shell wrapper runs `depmod` after `modules_install` while handling common missing-tool and missing-`System.map` cases gracefully.

## Important APIs/Data Structures
Inputs are one required `<kernelrelease>` argument and environment variables `DEPMOD`, `objtree`, and `INSTALL_MOD_PATH`. It constructs final arguments as `-ae -F "${objtree}/System.map"` plus optional `-b "$INSTALL_MOD_PATH"`.

## Control Flow
The script validates the argument count, defaults `DEPMOD` to `depmod`, skips with a warning if `System.map` is unreadable, appends `/sbin` to `PATH`, skips with a warning if depmod is unavailable, builds the argument list, and `exec`s depmod for the kernel release.

## Dependencies
It is POSIX shell using `test`, `command -v`, `echo`, and external `depmod` from kmod. It depends on kernel make exporting `objtree`.

## Integration Points
The kernel build invokes this wrapper during `make modules_install`. `INSTALL_MOD_PATH` supports staged installations where depmod must use a base directory.

## Risks
The command lookup uses `[ -z $(command -v $DEPMOD) ]`, which can be fragile if the command path contains whitespace. Missing `System.map` or depmod are warnings with exit 0, so automation must inspect logs if dependency generation is required.

## Test/Build Signals
Signals are a final `depmod -ae -F ... <release>` exec, warnings for missing `System.map` or depmod, and correct `-b` inclusion for staged installs. Tests should cover bad argument count, custom `DEPMOD`, missing map, and `INSTALL_MOD_PATH`.
