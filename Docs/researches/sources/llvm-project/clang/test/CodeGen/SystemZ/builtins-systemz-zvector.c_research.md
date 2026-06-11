# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector.c

Source group: `group-005718-20aab3b53257`
Grouped report: `Docs/researches/groups/group-005718-20aab3b53257_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector.c`

- Purpose: exhaustive CodeGen regression for SystemZ z/Vector builtins on `z13`, checking both LLVM IR and final mnemonics for integer, mask/bool, string/search, memory, gather/scatter, permutation, reduction, and double-precision floating-point operations.
- Important symbols/configuration: `REQUIRES: systemz-registered-target`; `-target-cpu z13 -triple s390x-linux-gnu -O2 -fzvector -flax-vector-conversions=none`; many `volatile` global vectors/scalars/pointers force observable loads/stores; coverage is split across `test_core`, `test_compare`, `test_integer`, `test_string`, and `test_float`; `cc` is used for builtins returning condition-code side effects.
- Dependencies and lowering surface: depends on `<vecintrin.h>` builtin overloads and checks direct lowering to `llvm.s390.*` intrinsics, generic LLVM vector ops (`extractelement`, `insertelement`, `shufflevector`, `icmp`, `fcmp`, `ctlz/cttz/ctpop`, `fabs/sqrt/fma`, conversions), and SystemZ assembly mnemonics such as `vperm`, `vpdi`, `vsel`, `vl/vst`, `vacc*`, `vsum*`, `vistr*`, `vfae*`, `vstrc*`, `vftcidb`.
- Integration role: this is effectively the backend contract for Clang’s SystemZ vector header on pre-z14 hardware, proving that overloaded C builtins map to the expected IR shape and instruction selection across type families, immediate encodings, and condition-code-returning variants.
- Risks and study notes: the file is intentionally brittle to intrinsic renames, IR poison/constant canonicalization, and instruction-selection changes; good study anchors are the operation clusters: extraction/insertion and load/store forms, compare/all/any predicates, integer bit-twiddling/rotates/shifts, string-search builtins, and emulated paths marked `(emulated)` where no single hardware opcode is expected.
