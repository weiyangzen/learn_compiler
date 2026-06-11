# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiCondCode.h

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiCondCode.h`
- Purpose: Lanai conditional-code enum and string/suffix mapping helpers.
- Important symbols: `LPCC::CondCode`, `lanaiCondCodeToString`, `suffixToLanaiCondCode`.
- Dependencies/integration: used by asm parser, printer, and likely instruction definitions.
- Risks/study notes: many aliases share numeric values (`ICC_HI`/`ICC_UGT`, etc.); suffix parsing is ordered so `"t"` is intentionally last.
