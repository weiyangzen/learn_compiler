# Research: sources/llvm-project/clang/test/Preprocessor/avr-attiny104.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/avr-attiny104.c`
Purpose: validates AVR macros for `attiny104`. Important symbols/configuration: `__AVR_ARCH__ 100`, `__AVR_ATtiny104__`, explicit absence of `__AVR_HAVE_MUL__`. Dependencies: AVR target tables and predefines emission. Integration role: confirms tiny AVR cores expose a different architecture class than classic AVR5 devices. Risks: high sensitivity to MCU capability database updates. Study notes: complements the previous test by showing lack of multiply hardware is part of the macro ABI.
