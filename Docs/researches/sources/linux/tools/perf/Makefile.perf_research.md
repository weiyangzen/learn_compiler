# Research: sources/linux/tools/perf/Makefile.perf

## Purpose
Defines the main perf build, preparation, generated sources, libraries, programs, tests, installation, BPF skeleton generation, and cleanup rules.

## Important APIs/Data Structures
- Build knobs documented at the top include `O`, `ARCH`, `CROSS_COMPILE`, `NO_*`, `CORESIGHT`, `BUILD_BPF_SKEL`, and others.
- Internal libraries include libapi, libbpf, libsubcmd, libsymbol, libperf, bench/test/ui/util archives, and pmu-events archive.
- `PROGRAMS`, `ALL_PROGRAMS`, `OTHER_PROGRAMS`, `LANG_BINDINGS`, and `DLFILTERS` define outputs.
- `prepare` depends on version files, arch headers, generated beauty tables, libraries, and BPF skeletons.

## Control Flow
The file establishes source/output paths and tools, optionally builds `fixdep` first, includes `Makefile.config`, configures library output directories, declares generated source rules, builds object files via `tools/build/Makefile.build`, links perf and helper programs, delegates sub-library builds, exposes documentation/tag/check targets, installs binaries/tests/scripts, and cleans generated artifacts.

## Dependencies
Depends on the broader kernel tools build system, `Makefile.config`, arch Makefiles, shell/awk/flex/bison, sub-library Makefiles, documentation tooling, optional BPF/bpftool/clang/BTF inputs, and many generated-table scripts.

## Integration Points
This is the implementation target called by the wrapper `Makefile`. It integrates perf's C/C++ sources, generated syscall/beauty tables, libperf/libbpf/subcmd/symbol libraries, Python bindings, JVMTI, dlfilters, tests, and documentation.

## Risks
The build graph is broad and sensitive to `OUTPUT` path handling. Generated files and feature dumps must match configuration. BPF skeleton generation can fail if BTF or bpftool inputs are missing. Clean rules must avoid leaving stale generated files.

## Test/Build Signals
Key signals are successful `prepare`, final `perf` link, `check` sparse target, install targets, generated `FEATURE-DUMP`, and clean removal of objects/generated files. Missing dependency errors usually originate from included `Makefile.config`.
