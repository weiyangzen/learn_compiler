# Research: sources/linux/arch/x86/lib/kaslr.c

## Purpose
Supplies early-boot entropy collection and mixing for x86 KASLR base and memory randomization, usable in both compressed and regular-kernel contexts.

## Important APIs/Data Structures
- `i8254()` samples the legacy PIT counter as a fallback entropy source.
- `kaslr_get_random_long(const char *purpose)` is the public entropy-mixing routine.
- Compile-time stubs/macros swap between compressed-boot and regular-kernel implementations of debug output, CPU feature tests, and boot seed retrieval.

## Control Flow
- `kaslr_get_random_long()` starts from the boot seed, optionally logs the entropy sources used, then mixes in `RDRAND`, `RDTSC`, or PIT-derived values depending on CPU availability.
- A circular multiply/add mix step diffuses bits before returning the final random value.
- If neither `RDRAND` nor `TSC` is available, the function falls back to the PIT timer.

## Dependencies
- Includes KASLR, TSC, archrandom, e820, and shared IO headers; regular-kernel builds also include cpufeature and setup headers.
- Uses early boot IO port access and architecture feature tests.

## Integration Points
- Shared between compressed kernel startup and the normal kernel for KASLR-related entropy needs.
- Uses `kaslr_offset()` as the regular-kernel boot-seed source when not building the compressed boot code.

## Risks
- Early-boot entropy is inherently limited and hardware-dependent; fallback sources may be weak on deterministic or virtualized hardware.
- This code runs very early, so only a narrow subset of helpers and side effects are available.

## Test/Build Signals
- Build must succeed in both compressed and regular-kernel contexts.
- Runtime signal is visible through KASLR behavior and optional early debug strings when a `purpose` string is provided.
