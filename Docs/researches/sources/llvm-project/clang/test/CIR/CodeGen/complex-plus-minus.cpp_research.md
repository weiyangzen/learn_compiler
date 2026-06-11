# Research: sources/llvm-project/clang/test/CIR/CodeGen/complex-plus-minus.cpp

Source group: `group-005056-e9e3def07b71`
Grouped report: `Docs/researches/groups/group-005056-e9e3def07b71_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/complex-plus-minus.cpp`
- Purpose: regression coverage for binary `+`/`-` on `_Complex` integers and floats in CIR, CIR-lowered LLVM, and legacy Clang LLVM.
- Important symbols/config: `cir.complex.add`, `cir.complex.sub`, `cir.alloca/load/store`; `RUN` lines compare `-emit-cir`, `-fclangir -emit-llvm`, and plain `-emit-llvm` on `x86_64-unknown-linux-gnu`.
- Dependencies: relies on `FileCheck`, `%clang_cc1`, and CIR complex type spellings like `!cir.complex<!s32i>` / `!cir.complex<!cir.float>`.
- Integration role: checks that CIR keeps complex arithmetic as first-class ops, while LLVM lowering expands to `{real, imag}` aggregates with `extractvalue`/`insertvalue`; OGCG remains scalarized via GEP/load/store.
- Risks: narrow coverage only for add/sub, only `int`/`float`, and only simple temporaries plus left-associated nesting; no ABI, volatile, promotion, or overflow/FP-edge checks.
- Study notes: `foo3`/`foo6` are the useful shape tests because they show CIR preserving nested complex expressions and LLVM rebuilding aggregates between steps.
