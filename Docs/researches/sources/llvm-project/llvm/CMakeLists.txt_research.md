# Research: sources/llvm-project/llvm/CMakeLists.txt

Source group: `group-006140-77b9998f63f5`
Grouped report: `Docs/researches/groups/group-006140-77b9998f63f5_research.md`

## `sources/llvm-project/llvm/CMakeLists.txt`
- Purpose: top-level LLVM build-system entry point; defines project metadata, global options, target/runtimes selection, dependency checks, output dirs, feature toggles, subdirectory inclusion, generated headers, packaging, tests, docs, benchmarks, and install targets.
- Important symbols/configuration: `cmake_minimum_required(VERSION 3.20.0)`; project `LLVM`; required C++ standard 17; key cache variables include `LLVM_ENABLE_PROJECTS`, `LLVM_ENABLE_RUNTIMES`, `LLVM_TARGETS_TO_BUILD`, `LLVM_EXPERIMENTAL_TARGETS_TO_BUILD`, `LLVM_BUILD_LLVM_DYLIB`, `LLVM_LINK_LLVM_DYLIB`, `LLVM_ENABLE_ASSERTIONS`, `LLVM_INCLUDE_*`, `LLVM_BUILD_*`, `LLVM_USE_SANITIZER`, `LLVM_CCACHE_BUILD`, `LLVM_ENABLE_Z3_SOLVER`, `LLVM_ENABLE_LIBXML2`, `LLVM_ENABLE_ZLIB/ZSTD/CURL/ICU`, Darwin dylib naming toggles, and install/layout paths.
- Dependencies: pulls many helper modules from `../cmake/Modules`; depends on Python3 for tests/config; interacts with external packages like Z3, libffi, libxml2, zlib, zstd, libedit, curl, TFLite, TensorFlow AOT, benchmark, and platform toolchains; adds many source subdirectories (`lib`, `tools`, `runtimes`, `docs`, `benchmarks`, etc.).
- Integration role: source of truth for monorepo build composition and policy. It wires Clang as a project under LLVM, auto-enables dependencies like `mlir` for `flang` and `clang` for `lldb`, generates config headers/defs used across the tree, and controls installation/export behavior.
- Risks: very high configuration surface means option interactions can be subtle; comments document ABI-sensitive Darwin defaults for `libclang`/`libLTO`; deprecated modes (`LLVM_ENABLE_PROJECTS=openmp`, project-form runtimes) intentionally fail/warn; many branches are platform-specific and easy to regress.
- Study notes: prioritize understanding these flows: project/runtimes expansion, target enumeration and generated `*.def` files, cross-compilation/host-tools logic, test/doc/benchmark inclusion gates, and install target synthesis. This file is build policy, not just directory plumbing.
