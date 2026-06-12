# Research: sources/linux/tools/tracing/rtla/Makefile

## Purpose
This Makefile builds, installs, tests, documents, and packages the `rtla` real-time Linux analysis tool. It handles normal in-tree builds, optional BPF skeleton generation, unit-test inclusion, static builds, cleanup, and example BPF object generation.

## Important APIs/Data Structures
Important variables include `RTLA`, `RTLA_IN`, `VERSION`, `DOCSRC`, `FEATURE_TESTS`, `FEATURE_DISPLAY`, `BUILD_BPF_SKEL`, `SYSTEM_BPFTOOL`, `CLANG`, `CFLAGS`, `LDFLAGS`, and `EXTLIBS`. Key targets include `all`, `$(RTLA)`, `static`, `rtla.%`, `$(RTLA_IN)`, `src/timerlat.bpf.o`, `src/timerlat.skel.h`, `example/timerlat_bpf_action.o`, `tests/bpf/bpf_action_map.o`, `clean`, `check`, and `examples`.

## Control Flow
The Makefile resolves `srctree` and `OUTPUT`, includes shared tools build infrastructure, includes `Makefile.rtla` and unit-test rules, conditionally includes feature checks and `Makefile.config`, and builds `rtla-in.o` through `make $(build)=rtla`. When BPF skeletons are enabled, clang builds BPF objects and bpftool generates `src/timerlat.skel.h`; otherwise a stub skeleton header is emitted.

## Dependencies
Core dependencies are kernel tools build scripts, libtraceevent, libtracefs, and source build metadata. Optional dependencies include libcpupower, libcheck, libbpf, clang BPF CO-RE support, and bpftool skeleton support.

## Integration Points
The parent tracing Makefile descends into this file. `Makefile.config` decides feature availability, `Makefile.rtla` supplies install/doc/tarball targets and compiler defaults, and `tests/unit/Makefile.unit` supplies unit-test artifacts. Runtime source integration is in `src/*.c` and generated `timerlat.skel.h`.

## Risks
BPF skeleton fallback writes a stub header, so source must compile both with and without `HAVE_BPF_SKEL`. `install` can run without rebuilding the binary. `clean` removes generated BPF artifacts and broad `rtla-*` files in the current output context. Cross-builds must keep `CLANG`, `SYSTEM_BPFTOOL`, `PKG_CONFIG`, and `OUTPUT` consistent.

## Test/Build Signals
Good signals are successful `make -C tools/tracing/rtla`, generated `src/timerlat.skel.h`, linked `rtla`, optional `make check`, and `make examples`. Feature output should show which optional BPF, cpupower, and check capabilities were enabled.
