# Research: sources/linux/arch/arm64/include/asm/vdso/clocksource.h

## Purpose
- Extends the generic vDSO clocksource enumeration with ARM64 arch timer modes.

## Important APIs/data structures
- `VDSO_ARCH_CLOCKMODES` injects `VDSO_CLOCKMODE_ARCHTIMER` and `VDSO_CLOCKMODE_ARCHTIMER_NOCOMPAT` into the generic clocksource table.

## Control flow
- Compile-time only: generic vDSO code expands this macro while building per-architecture clock mode enums or switch tables.

## Dependencies
- Consumed by generic `vdso/clocksource.h` logic and by ARM64 vDSO timekeeping helpers.

## Integration points
- This is the point where ARM64 declares that both compat and native tasks can use the architected timer, while one mode is restricted to 64-bit tasks.

## Risks
- Wrong ordering or missing entries would break ABI expectations between the datapage clock mode and the arch-specific read path.

## Test/build signals
- No local tests; correctness is inferred from successful vDSO time code compilation and runtime clocksource selection.
