# Research: sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_private_codegen.cpp

Source group: `group-005974-828f4df1e54a`
Grouped report: `Docs/researches/groups/group-005974-828f4df1e54a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_generic_loop_private_codegen.cpp`
Purpose: large codegen regression suite for `target teams loop private(...)`, covering scalar, array, class-type, reference, global/static, lambda-capture, host-vs-device compilation, and 64-bit vs 32-bit target ABI differences.

Important symbols/configuration: core source entities are `struct St`, template `struct S<T>` with user-defined ctors/dtor and conversion operator, volatile globals `g` and `g1`, templated `tmain<T>()`, and `main()` with two modes selected by `LAMBDA`. The extensive `RUN:` matrix covers host codegen (`CHECK1`, `CHECK3`, `CHECK5`), simd-only no-runtime cases, and target-device compilation fed by host IR bitcode (`CHECK13`, `CHECK15`, `CHECK17`). `HCHECK` comments summarize higher-level expectations, while FileCheck bodies validate emitted constructors/destructors, array ctor/dtor loops, stack allocation of privatized objects, reference privatization via temporary pointers, and offload entry ABI differences between pointer widths.

Dependencies/integration role: integrates Clang C++ object-lifetime lowering with OpenMP privatization and libomptarget ABI. It checks that class-type privates are default-constructed per outlined region, arrays of class types get elementwise ctor/dtor loops, copied objects use `llvm.memcpy`, and device-side outlined entries consume the host-generated context layout correctly under `-fopenmp-is-target-device`.

Risks: this is highly brittle. It locks in ctor/dtor emission order, stack layout patterns, pointer-width-specific IR, lambda closure lowering details, and host/device context unpacking conventions. Because it mixes C++ ABI behavior with OpenMP lowering, unrelated changes in either area can break checks. The use of volatile globals and references also makes it sensitive to aliasing or load/store canonicalization changes.

Study notes: this is the richest file here for studying privatization semantics. It shows which entities are actually materialized as private locals, how reference privates become pointer temporaries to privatized storage, why globals are “skipped” in some comments, and how non-trivial types force explicit lifetime management inside the outlined OpenMP region. It also demonstrates the distinct device-entry signature shape used when compiling with `-fopenmp-is-target-device` and a host IR file.
