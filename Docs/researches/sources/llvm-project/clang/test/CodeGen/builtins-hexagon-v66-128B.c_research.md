# Research: sources/llvm-project/clang/test/CodeGen/builtins-hexagon-v66-128B.c

Source group: `group-005756-ae7952c4e143`
Grouped report: `Docs/researches/groups/group-005756-ae7952c4e143_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-hexagon-v66-128B.c`
Purpose: Targeted Hexagon v66 HVX 128-byte CodeGen test for a small set of newer vector builtins.

Important symbols/configuration: `HEXAGON_VecPred128`, `HEXAGON_Vect1024`, `HEXAGON_Vect2048`; `RUN` enables `-target-cpu hexagonv66 -target-feature +hvxv66 -target-feature +hvx-length128b`. Functions `test1`, `test26`-`test30` check `vaddcarrysat_128B`, `vrotr_128B`, `vsatdw_128B`, `vasr_into_128B`, `vaddcarryo_128B`, and `vsubcarryo_128B`.

Dependencies: HVX v66 builtin declarations and the 128B-specific LLVM Hexagon intrinsics, including predicate-typed operands and struct returns like `{ <32 x i32>, <128 x i1> }`.

Integration role: Confirms that 128-byte HVX overloads resolve to `.128B` intrinsics with the right vector widths and predicate widths. It also checks the pointer-output ABI pattern for carry-out predicates via `&q1`.

Risks: Small focused coverage. It does not check how the returned predicate is written back to memory, only that the correct intrinsic is called. Like other CodeGen tests, it is compile-shape oriented rather than semantic.

Study notes: `__builtin_HEXAGON_V6_vandvrt_128B(q1, -1)` is used as a predicate materialization helper before calling `vaddcarrysat`. `vasr_into_128B` is the notable wide-accumulator case because it mixes `1024`-bit and `2048`-bit vector types.
