# Research: sources/llvm-project/clang/test/Frontend/fixed_point_errors.cpp

Source group: `group-005823-282577b468ae`
Grouped report: `Docs/researches/groups/group-005823-282577b468ae_research.md`

## `sources/llvm-project/clang/test/Frontend/fixed_point_errors.cpp`
- Purpose: C++-mode negative coverage for fixed-point availability and literal/type errors.
- Important symbols: `#ifdef WITHOUT_FIXED_POINT` branches, bad integer-suffix uses, and a bad pointer initialization from `10.0k`.
- Dependencies/config: two runs, one plain C++ with `-DWITHOUT_FIXED_POINT`, one with `-ffixed-point`.
- Integration role: confirms C++ mode follows the same feature gating and basic typing rules as C, while also checking ordinary C++ initialization diagnostics.
- Risks: limited coverage, but still sensitive to parser wording around unknown type names and literal suffix recognition.
- Study notes: useful to contrast with `fixed_point_not_enabled.c`; this is the C++ analogue.
