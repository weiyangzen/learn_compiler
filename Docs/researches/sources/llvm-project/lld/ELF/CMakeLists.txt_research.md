# Research: sources/llvm-project/lld/ELF/CMakeLists.txt

## Purpose

This CMake file defines the `lldELF` library target and its generated option parser dependency. It is the build manifest for the ELF linker implementation and lists the architecture backends, core ELF linker passes, LLVM components, external compression libraries, and generated targets required to build lld’s ELF flavor.

## Important APIs/data structures

The file uses LLVM/lld CMake macros and variables rather than C++ APIs. Important build constructs are `set(LLVM_TARGET_DEFINITIONS Options.td)`, `tablegen(LLVM Options.inc -gen-opt-parser-defs)`, `add_public_tablegen_target(ELFOptionsTableGen)`, and `add_lld_library(lldELF ...)`.

Conditional variables `imported_libs` and `zstd_target` collect optional zlib and zstd link libraries depending on `LLVM_ENABLE_ZLIB`, `LLVM_ENABLE_ZSTD`, and `LLVM_USE_STATIC_ZSTD`.

## Control flow

CMake first configures TableGen to generate `Options.inc` from `Options.td` and publishes `ELFOptionsTableGen` as a dependency. It conditionally adds `ZLIB::ZLIB` and a zstd target to `imported_libs`.

`add_lld_library(lldELF ...)` then declares all source files for the ELF linker library. The listed sources include architecture backends such as RISC-V, SPARC V9, SystemZ, x86, and x86-64, plus shared passes such as BP section ordering, call-graph sorting, DWARF support, driver logic, input/output sections, relocations, scripts, symbols, synthetic sections, targets, thunks, and writer.

The target links LLVM components including target backends, object, MC, LTO, profile data, debug info DWARF, support, target parser, and transform utilities. It links `lldCommon`, optional compression libraries, and pthread support, and depends on generated options and LLVM intrinsics.

## Dependencies

This build file depends on LLVM’s CMake infrastructure, TableGen, optional imported zlib/zstd CMake targets, `lldCommon`, LLVM component libraries, and `${LLVM_TARGETS_TO_BUILD}`.

## Integration points

Every C++ file in this work item is included directly or indirectly in this target: the architecture sources, `BPSectionOrderer.cpp`, `CallGraphSort.cpp`, and `DWARF.cpp` appear in the source list, while headers such as `Config.h`, `TargetImpl.h`, `BPSectionOrderer.h`, `CallGraphSort.h`, and `DWARF.h` are consumed by those sources and other target sources.

## Risks

Build failures can arise if optional compression targets are not defined consistently with LLVM configuration flags. Adding a new source without listing it here can compile in local IDE workflows but fail in the official build. Generated option parser dependencies must remain ordered so `Options.inc` exists before sources include it.

## Test/build signals

The primary signal is successful configuration and build of the `lldELF` target. Secondary signals include TableGen generation of `Options.inc`, correct linking with or without zlib/zstd, and successful execution of ELF lld tests that exercise the listed source files.
