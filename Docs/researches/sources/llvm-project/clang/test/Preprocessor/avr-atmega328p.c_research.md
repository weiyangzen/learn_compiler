# Research: sources/llvm-project/clang/test/Preprocessor/avr-atmega328p.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/avr-atmega328p.c`
Purpose: validates AVR predefined macros for `atmega328p`. Important symbols/configuration: `__AVR_ARCH__ 5`, `__AVR_ATmega328P__`, presence of `__AVR_HAVE_LPMX__`, `MOVW`, `MUL`, absence of `EIJMP_EICALL`. Dependencies: `%clang_cc1 -triple avr-unknown-unknown -target-cpu atmega328p -E -dM`. Integration role: keeps device-specific AVR feature macros aligned with backend target tables. Risks: target-cpu spelling or feature inventory drift would break embedded headers. Study notes: compare with `attiny104` for how per-MCU capability macros vary.
