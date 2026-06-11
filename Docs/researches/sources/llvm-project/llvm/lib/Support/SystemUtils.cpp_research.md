# Research: sources/llvm-project/llvm/lib/Support/SystemUtils.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/SystemUtils.cpp`
- Very small utility file: `CheckBitcodeOutputToConsole` warns if a `raw_ostream` targets a displayed terminal.
- Integration role is user-safety around emitting raw bitcode to interactive consoles; it prints the warning to `errs()` and returns `true` when the caller should consider blocking output.
- Risks/study notes: the check is intentionally narrow (`is_displayed()` only), so it is advisory rather than a comprehensive “binary-safe output” detector.
