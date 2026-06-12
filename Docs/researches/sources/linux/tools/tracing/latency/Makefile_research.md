# Research: sources/linux/tools/tracing/latency/Makefile

## Purpose
This Makefile builds and installs the `latency-collector` userspace tool. It resolves `srctree` and `OUTPUT`, runs feature checks for trace libraries, builds through the kernel tools build system, and links the final binary.

## Important APIs/Data Structures
Key variables are `OUTPUT`, `LATENCY-COLLECTOR`, `LATENCY-COLLECTOR_IN`, `CC`, `LD`, `AR`, `PKG_CONFIG`, `FEATURE_TESTS`, `FEATURE_DISPLAY`, `CFLAGS`, `LDFLAGS`, `EXTLIBS`, `BINDIR`, and `INSTALL`. Main targets are `all`, `$(LATENCY-COLLECTOR)`, pattern target `latency-collector.%`, `$(LATENCY-COLLECTOR_IN)`, `install`, and `clean`.

## Control Flow
The Makefile computes output paths, includes `tools/build/Makefile.include`, and skips configuration for `clean` and `install` only targets. For configured builds it includes `tools/build/Makefile.feature` and `Makefile.config`, adds detected includes/libs to `CFLAGS`, builds `latency-collector-in.o` via `make $(build)=latency-collector`, and links the binary with `$(EXTLIBS)`.

## Dependencies
It depends on the kernel tools build system plus `libtraceevent` and `libtracefs` discovered through pkg-config. `Makefile.config` supplies the actual feature failure policy and library flags.

## Integration Points
The parent tracing Makefile calls this directory through `descend`. Installation copies `latency-collector` into `$(DESTDIR)/usr/bin` and strips it. The source file is `latency-collector.c`, compiled through generated build metadata.

## Risks
`install` does not depend on `all`, so invoking install without a built binary can fail. `clean` removes files in the current directory and generated feature state; incorrect `OUTPUT` assumptions can leave out-of-tree artifacts behind. Feature checks are skipped for install, so missing libraries may be discovered only at link/build time.

## Test/Build Signals
Signals include successful `make -C tools/tracing/latency`, `FEATURE-DUMP` generation, link of `latency-collector`, and pkg-config detection of `libtraceevent` and `libtracefs`. `make clean` should remove objects, command files, `fixdep`, `FEATURE-DUMP`, and `feature/`.
