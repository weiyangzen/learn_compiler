# Research: sources/linux/samples/check-exec/Makefile

## Purpose
- Kbuild fragment and convenience targets for building the check-exec sample interpreter and securebit wrapper.

## Important APIs/Data Structures
- `userprogs-always-y` lists `inc` and `set-exec` as sample user programs.
- `userccflags += -I usr/include` adds generated UAPI headers needed for securebit constants.
- `all` delegates to `$(MAKE) -C ../.. samples/check-exec/`; `clean` delegates to the kernel build clean target for this directory.

## Control Flow
- The Makefile is consumed by Kbuild for normal sample builds and exposes simple local `all`/`clean` phony targets.

## Dependencies
- Depends on kernel build infrastructure and generated UAPI headers.
- The sample requires `inc.c` and `set-exec.c` to compile.

## Integration Points
- Connects the check-exec sample sources to the broader Linux samples build.
- Supports documentation/selftest workflows that invoke the sample binaries.

## Risks
- Direct compilation outside Kbuild may miss generated securebit definitions.
- The local `all` target assumes the directory depth relative to the kernel root.

## Test/Build Signals
- Build signal is creation of `inc` and `set-exec` user binaries.
- Clean signal is removal of generated sample build outputs.
