# Research: sources/linux/tools/perf/Makefile.config

## Purpose
Detects perf build features, configures compiler/linker flags, resolves optional dependencies, and records detected configuration for the main perf build.

## Important APIs/Data Structures
- `.config-detected` and `FEATURE-DUMP` capture detected feature variables.
- `CFLAGS`, `CXXFLAGS`, `HOSTCFLAGS`, `LDFLAGS`, and `EXTLIBS` are progressively built.
- Feature gates include libelf, libdw, libunwind, libbpf, libtraceevent, CoreSight/libopencsd, zlib, zstd, Python, Perl, JVMTI, GTK2, capstone, LLVM, demangling, NUMA, Rust, and BPF skeletons.
- Installation path variables such as `prefix`, `bindir`, `perfexecdir`, `libdir`, and quoted `_SQ` forms are defined.

## Control Flow
The file initializes source/output paths, compiler behavior, arch-specific flags, dependency feature-check flags, warning/debug modes, include paths, and baseline libraries. It runs feature checks, promotes or disables optional capabilities, errors on required missing dependencies, sets install paths, prints verbose feature output when requested, and regenerates the feature dump.

## Dependencies
Depends on kernel tools make infrastructure, `Makefile.arch`, `Makefile.feature`, `utilities.mak`, pkg-config, flex, bison, compilers, and many optional system libraries.

## Integration Points
Included by `Makefile.perf` for configured builds. Arch Makefiles such as `arch/arm/Makefile` and `arch/arm64/Makefile` are optionally included based on `SRCARCH`.

## Risks
Feature interactions are complex: disabling libelf cascades into BPF, DWARF, unwind, and JVMTI changes. Cross-compilation relies on correct pkg-config and compiler target settings. Some dependencies are hard errors while others silently disable features with warnings.

## Test/Build Signals
Signals include `.config-detected`, `FEATURE-DUMP`, verbose `VF=1` output, warnings about disabled features, and hard errors for missing required tools such as flex, bison, or libtraceevent unless disabled.
