# Research: sources/llvm-project/clang/lib/Basic/Targets/RISCV.h

Source group: `group-004854-6af209596628`
Grouped report: `Docs/researches/groups/group-004854-6af209596628_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/RISCV.h`
Declares `RISCVTargetInfo` with persistent `ABI`, `CPU`, parsed `ISAInfo`, and booleans for fast unaligned scalar access and experimental extensions, plus 32/64-bit subclasses. Important hooks include ABI setters, atomic-width setters keyed off `zalrsc`, vector-type/vscale support, CF-protection support, Linux-only `__builtin_cpu_*` enablement, and feature-name validation. Integration role is the frontend state container for RISC-V ISA/ABI semantics; study note: many methods assume `ISAInfo` has already been initialized by feature handling, so initialization order matters.
