# Research: sources/linux/arch/x86/lib/cpu.c

## Purpose
Provides small helpers to decode x86 CPUID signature fields into architectural family, model, and stepping values.

## Important APIs/Data Structures
- Exports `x86_family()`, `x86_model()`, and `x86_stepping()`.
- These functions implement the Intel/AMD extended-family and extended-model decoding rules from a raw signature integer.

## Control Flow
- `x86_family()` extracts bits `[11:8]` and adds the extended family for family `0xf`.
- `x86_model()` reuses `x86_family()`, extracts bits `[7:4]`, and folds in extended model bits for family `>= 0x6`.
- `x86_stepping()` returns bits `[3:0]`.

## Dependencies
- Includes `linux/types.h`, `linux/export.h`, and `asm/cpu.h`.

## Integration Points
- Exported GPL symbols for users that need canonical decoding of CPUID signatures.
- Likely used by CPU-identification, reporting, and quirk-selection code.

## Risks
- Logic is simple but architecture-specific; incorrect bit handling would propagate wrong CPU IDs broadly.
- Any caller passing a nonstandard signature format would get plausible but meaningless output.

## Test/Build Signals
- Straight C helpers with GPL exports; compile/link success is trivial.
- Runtime validation is easy through known CPUID signature decoding in CPU-detection paths.
