# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/xsfvcp-xvw.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/xsfvcp-xvw.c`
Purpose: exhaustive CodeGen coverage for non-overloaded SiFive `xsfvcp` widening-convert intrinsics in the `vvw`, `xvw`, `ivw`, and `fvw` families, with and without `_se`, across RV32 and RV64.

Important symbols/configuration:
- `#include <sifive_vector.h>` supplies the builtin wrappers and RVV typedefs.
- `p27_26` and `p26` encode immediate control bits passed as the first intrinsic operand; `simm5` exercises signed-immediate forms.
- `RUN` lines enable `+v`, `+zfh`, `+xsfvcp`; both `riscv32` and `riscv64` are checked.
- FileCheck patterns verify exact lowering to `llvm.riscv.sf.vc.*` intrinsics, including scalar-width differences (`i32` vs `i64` VL/control operands).

Dependencies/integration role:
- Depends on Clang’s RISCV builtin mapping, LLVM intrinsic selection, RVV scalable vector typing, and the SiFive vendor extension header.
- Acts as a broad ABI/codegen contract for many operand shapes: vector-vector, vector-scalar integer, vector-immediate, and vector-floating forms.

Risks:
- High duplication means easy drift between wrapper names, LMUL/SEW pairings, and expected IR mangling.
- The control-bit immediates are semantically opaque here; failures may be hard to localize without the header or backend definitions.
- `_se` vs non-`_se` variants differ only in intrinsic spelling, so accidental aliasing/regressions are plausible.

Study notes:
- The pattern is systematic: wrapper suffixes encode source/destination widths and LMUL scaling; expected IR names mirror that encoding.
- `vvw` widens from vector/vector inputs, `xvw` from vector/scalar integer, `ivw` from vector/immediate, `fvw` from vector/fp scalar.
- `_se` variants map to distinct LLVM intrinsics, not just flags on the same intrinsic.
