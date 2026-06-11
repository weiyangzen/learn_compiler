# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64RegisterInfo.td

Source group: `group-006408-da286d7e5fb3`
Grouped report: `Docs/researches/groups/group-006408-da286d7e5fb3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64RegisterInfo.td`

- **Purpose:** TableGen source for the AArch64 register universe: physical registers, subregister indices, register classes, tuple classes, asm operands, parser/decoder hooks, debug register numbers, and register categories.
- **Important symbols/configuration:** Defines `AArch64Reg`, core subregs (`sub_32`, `bsub`/`hsub`/`ssub`/`dsub`/`zsub`), artificial `_hi` subregs for lane-mask precision, numbered tuple subregs (`zsub0..3`, `qsub0..3`, `dsub0..3`), GPR/FPR classes, SVE predicate/data classes, SME ZA tile hierarchy (`ZAQ* -> ZAD* -> ZAS* -> ZAH* -> ZAB0 -> ZA`), and special fixed registers like `FFR`, `VG`, `FPCR`, `FPMR`, `FPSR`.
- **Dependencies/configuration:** Encodes many assembler/disassembler hooks as strings such as `ParserMethod`, `PredicateMethod`, `RenderMethod`, `EncoderMethod`, and `DecoderMethod`. It also sets `DwarfRegNum`/aliases that the debug/unwind path consumes.
- **Integration role:** Generates register-info artifacts used by `AArch64RegisterInfo.h/.cpp` and likely other backend pieces. It is the ABI/binary-tooling source of truth for register numbering, aliasing, tuple layout, and allocatability.
- **Risks/quirks:** Several comments explicitly state that code depends on consecutive numbering for `zsub*`, `qsub*`, `dsub*`, and `_HI` ranges; changing declaration order can silently break C++ logic. Artificial `_HI` registers exist only to support correct subregister-liveness/lane-mask behavior, so they are semantically important even though not addressable.
- **Study notes:** The file is easiest to read in layers: GPRs first, then NEON scalar/vector regs, then tuple/list operands, then SVE predicate/data regs, then SME matrix/tile regs. Keep an eye on `let isAllocatable = 0` regions: they explain what the allocator must never hand out.
