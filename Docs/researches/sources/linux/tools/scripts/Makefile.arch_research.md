# Research: sources/linux/tools/scripts/Makefile.arch

## Purpose

`Makefile.arch` normalizes host and target architecture names for Linux tools builds and derives whether the selected compiler target is 64-bit. It provides common variables consumed by many tools Makefiles.

## Important APIs/Data Structures

`HOSTARCH` is computed from `uname -m` through sed normalization rules. `ARCH` defaults to `HOSTARCH` when not provided. `SRCARCH` maps aliases such as `i386`, `x86_64`, `sparc32`, `sparc64`, `loongarch32`, and `loongarch64` to source-directory architecture names. `LP64` probes `__LP64__` through `$(CC) $(CFLAGS) -E`, and `IS_64_BIT` is set from that result.

## Control Flow

Make conditionals first derive host architecture, then default `ARCH`, assign `SRCARCH`, apply alias-specific overrides, and finally run a preprocessor probe to set `IS_64_BIT`.

## Dependencies

It depends on POSIX shell utilities, `uname`, `sed`, `tail`, and a working C preprocessor from `CC`. It also depends on Make variable override semantics for `ARCH`, `CC`, and `CFLAGS`.

## Integration Points

Tools Makefiles include this file when they need architecture-specific paths or 32/64-bit decisions outside the full kernel Kbuild environment. `SRCARCH` lines up tools builds with kernel source architecture directories.

## Risks

Architecture normalization can lag new `uname -m` strings. The LP64 probe reflects the compiler target, not necessarily the runtime host, which is correct for cross-builds but can surprise users. If `CC` is unset or unusable, `IS_64_BIT` may be wrong or the build may fail early.

## Test/Build Signals

Signals are visible in downstream builds that use `ARCH`, `SRCARCH`, and `IS_64_BIT`. Manual checks can run `make ARCH=...` with different compiler targets and inspect expanded variables.
