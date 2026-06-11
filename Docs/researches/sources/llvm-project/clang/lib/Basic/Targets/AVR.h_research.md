# Research: sources/llvm-project/clang/lib/Basic/Targets/AVR.h

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/AVR.h`
- Purpose: Declares AVR target layout, register model, asm constraint rules, and CPU-selection state.
- Important symbols/config: constructor hardcodes narrow AVR data model (16-bit pointers/ints, 8-bit alignments, single-precision `double`/`long double`); defines register names and extra aliases for `X/Y/Z` register halves; inline asm constraint validation covers AVR-specific register classes and immediate ranges; integer-type selection prefers `int` for 16-bit widths.
- Dependencies/integration: runtime CPU selection fills `ABI`, `DefineName`, `Arch`, and `NumFlashBanks`, which the `.cpp` consumes for macros; `handleAsmEscapedChar` is target-specific formatting support for inline assembly.
- Risks: data-layout choices are unconventional and central to ABI correctness; the immediate-constraint ranges include a documented frontend/backend mismatch for `I`, so related diagnostics need care.
- Study notes: compare constructor type settings with emitted macros in `.cpp`; AVR is one of the clearest examples of front-end data model divergence from mainstream C targets.
