# Research: sources/llvm-project/clang/test/OpenMP/atomic_codegen.cpp

Source group: `group-005844-5f9dc27ceff9`
Grouped report: `Docs/researches/groups/group-005844-5f9dc27ceff9_research.md`

## `sources/llvm-project/clang/test/OpenMP/atomic_codegen.cpp`
Purpose: C++ OpenMP atomic codegen test focused on atomic `read`, `write`, `update`, and `capture` inside `#pragma omp parallel`, with emphasis on exception-sensitive evaluation, temporaries, destructors, and debug locations.

Important symbols/configuration:
- `// RUN:` lines exercise C++ default, `-std=c++98`, `-std=c++11`, and debug-info mode, plus `-fopenmp-simd` negative-runtime coverage.
- Globals `a` and `b` are the shared atomic scalars under test.
- `struct St` has ctor/dtor and `get()` returning `int&`; it forces temporary lifetime and cleanup handling around atomic regions.
- `parallel_atomic_ewc()` checks:
  - atomic read/write through `St().get()`
  - atomic update/capture for `%=` lowered as CAS loops
  - destructor emission differences (`invoke` vs `call`) across language modes
  - acceptance of `hint(6)` on `s.field++`
- `foo()` calls an external `mayThrow()` and returns `a`; `parallel_atomic()` verifies EH-aware atomic lowering and `!dbg` placement for read/write/update/capture.

Dependencies/integration role:
- Depends on Clang C++ codegen, EH lowering, debug metadata emission, OpenMP atomic lowering, and FileCheck.
- Acts as a regression test where semantic side effects around atomics matter as much as the atomic operation itself.
- Confirms SIMD-only mode remains runtime-free (`__kmpc`/`__tgt` absent).

Risks:
- Fragile against changes in temporary materialization, destructor cleanup strategy, and IR EH structure.
- Debug-location checks are line-sensitive and can break from unrelated source edits.
- `hint(6)` is present but only lightly validated here; most assertions target surrounding atomic forms rather than hint-specific lowering.

Study notes:
- The core theme is “evaluate expression correctly, then perform atomic access/update safely,” not just atomic opcode selection.
- `%=` update/capture is a good example of Clang choosing a `cmpxchg` retry loop because there is no matching `atomicrmw`.
- The `TERM_DEBUG` checks show that exception edges terminate via `__clang_call_terminate` while atomic instructions still carry source locations.
