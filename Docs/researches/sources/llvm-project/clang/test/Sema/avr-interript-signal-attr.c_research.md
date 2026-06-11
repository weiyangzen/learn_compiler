# Research: sources/llvm-project/clang/test/Sema/avr-interript-signal-attr.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/avr-interript-signal-attr.c`
Purpose: AVR-specific `interrupt` and `signal` attribute validation. Important symbols show wrong target kinds, bad arity, non-void returns, unexpected parameters, and accepted empty/K&R-style declarations (`fooe`-`fooh`). Integration role: encodes AVR ISR signature policy distinct from x86’s stricter ABI rules.
