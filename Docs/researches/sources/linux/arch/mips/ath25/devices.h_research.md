# Research: sources/linux/arch/mips/ath25/devices.h

## Purpose
This header defines the shared ath25 SoC enumeration, helper prototypes, and utility macros used across the ath25 platform code.

## Important APIs/Data Structures
- `enum ath25_soc_type` distinguishes AR2312/AR2313/AR5312 and AR2315-family parts.
- `ATH25_REG_MS()` extracts masked-and-shifted register fields.
- Extern declarations expose `ath25_soc`, `ath25_board`, and `ath25_irq_dispatch`.
- Inline helpers `is_ar2315()` and `is_ar5312()` classify the active CPU family using `current_cpu_data.cputype`.

## Control Flow
No direct runtime logic beyond the inline family checks and register-field extraction macro.

## Dependencies
- Linux CPU definitions and the shared `ath25_platform.h` board-data type.

## Integration Points
Used by nearly every ath25 source file to share common state, backend selection logic, and register decoding idioms.

## Risks
- `is_ar2315()` currently equates the family with `CPU_4KEC`; if future compatible CPUs differ, the heuristic would need expansion.
- The shared global state declarations encourage tight coupling across the ath25 directory.

## Test/Build Signals
- Build-time inclusion is the primary signal.
- Runtime classification between AR5312 and AR2315 families depends on these helpers behaving as expected.
