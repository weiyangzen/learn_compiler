# Research: sources/llvm-project/clang/lib/Headers/riscv_mips.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/riscv_mips.h`
Purpose: exposes RISC-V `xmipsexectl` compatibility/control intrinsics with MIPS-style names.

Important symbols/configuration:
- Errors unless `__riscv` is defined.
- Defines `__riscv_intrinsic_xmipsexectl`.
- `__DEFAULT_FN_ATTRS` uses `target("xmipsexectl")`.
- Exports `__mips_pause`, `__mips_ehb`, `__mips_ihb`.

Dependencies:
- Builtins `__builtin_riscv_mips_pause`, `..._ehb`, `..._ihb`.

Integration role:
- Tiny vendor/compatibility header giving MIPS-named execution-control operations on RISC-V.

Risks:
- Semantic expectations may be confusing because the names are MIPS-flavored while the target is RISC-V.
- No extra documentation beyond names.

Study notes:
- Minimal header; the interesting part is the target feature string and naming compatibility intent.
