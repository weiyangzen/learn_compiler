# Research: sources/llvm-project/clang/test/Headers/target_include_new.cpp

Source group: `group-005826-46b55f8ebd64`
Grouped report: `Docs/researches/groups/group-005826-46b55f8ebd64_research.md`

## `sources/llvm-project/clang/test/Headers/target_include_new.cpp`
Purpose: regression test for OpenMP offload target include rewriting around C++ delete support. Important symbols/config: `Base` with a virtual destructor, `Derived` constructor inside `#pragma omp declare target`, host IR emitted to `%t-ppc-host.bc`, then target-device compilation checks that `_ZdlPv` exists even without `#include <new>`. Dependencies: OpenMP device wrapper headers and host-IR handoff via `-fopenmp-host-ir-file-path`. Integration role: proves target-side C++ runtime support exposes plain `operator delete(void*)`. Risks/study: this is ABI/symbol-availability sensitive rather than semantic.
