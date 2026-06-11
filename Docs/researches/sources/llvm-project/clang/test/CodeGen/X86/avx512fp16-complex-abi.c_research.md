# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512fp16-complex-abi.c

Source group: `group-005727-0cc24dde53e9`
Grouped report: `Docs/researches/groups/group-005727-0cc24dde53e9_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512fp16-complex-abi.c`
Purpose: targeted ABI test for `_Complex _Float16` on 32-bit Linux with AVX512-FP16 enabled.

Important symbols/configuration:
- Single function `f16(_Complex _Float16 A, _Complex _Float16 B)`.
- `RUN` line uses `-triple i386-unknown-linux-gnu -target-feature +avx512fp16`.
- The check expects return type `<2 x half>` and byval arguments shaped as `{ half, half }`.

Dependencies:
- Clang complex-half lowering and 32-bit x86 ABI rules.

Integration role:
- Locks down the ABI representation so the backend can return the complex-half result in `xmm0`, as the source comment states.
- Serves as a narrow regression for half-complex calling convention, separate from the larger aggregate ABI file.

Risks:
- ABI details here are target- and type-specific; small classifier changes will break the check.
- Because the file is minimal, it only covers one return/pass pattern.

Study notes:
- The essential rule under test is that `_Complex _Float16` is treated as a packed two-half value in IR, not spilled into a larger aggregate form.
