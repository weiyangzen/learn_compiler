# Research: sources/gcc/libsanitizer/asan/asan_shadow_setup.cpp

## Purpose
`asan_shadow_setup.cpp` is responsible for reserving and protecting ASan shadow memory ranges during startup. It translates the architecture-specific mapping constants into actual virtual-memory reservations and handles fallback layouts when the preferred range is unavailable.

## Important APIs/data structures
- `InitializeShadowMemory()`: primary entry point called from ASan runtime initialization.
- `ProtectGap(uptr addr, uptr size)`: protects or backs the shadow gap depending on `protect_shadow_gap`.
- `MaybeReportLinuxPIEBug()`: emits a Linux/x86_64/aarch64/riscv64 advisory when the mapping conflict may be caused by `ELF_ET_DYN_BASE`.
- Key mapping globals/constants: `__asan_shadow_memory_dynamic_address`, `kLowShadowBeg`, `kHighShadowEnd`, `kMidMemBeg`, `kMidMemEnd`, gap boundaries, and `kDefaultShadowSentinel`.

## Control flow
Initialization begins by marking the shadow base as uninitialized. If the configured low shadow start equals the dynamic sentinel, the file calls `FindDynamicShadowStart()` and treats Linux as capable of accepting the resulting full shadow range. It then updates `__asan_shadow_memory_dynamic_address` so compiler instrumentation uses the chosen address.

Next it checks whether the full low-to-high shadow range is available. On Linux x86_64 LP64 with non-fixed mapping, it can also synthesize a three-part layout (`low`, `mid`, `high`) by assigning `kMidMemBeg`/`kMidMemEnd` if the flat layout conflicts. Depending on availability, it reserves low/high or low/mid/high shadow ranges and protects corresponding gaps. If no compatible layout is available, it attempts a re-exec without ASLR, reports the conflicting range, optionally prints a Linux PIE hint, dumps the process map, and aborts.

## Dependencies
- `asan_internal.h` for flags, reporting, re-exec, and memory helpers.
- `asan_mapping.h` for all shadow/memory boundary macros and translation helpers.
- Platform support exclusions: Fuchsia supplies its own implementation and is compiled out here.

## Integration points
- Called from `AsanInitInternal()` before allocator initialization proceeds.
- Publishes the final dynamic shadow base via `__asan_shadow_memory_dynamic_address`, which instrumentation and other runtime code consume.
- Relies on `ReserveShadowMemoryRange()`, `MemoryRangeIsAvailable()`, and gap-protection helpers from lower-level sanitizer memory management code.

## Risks
- The logic is highly platform- and layout-sensitive; small kernel or loader changes can make previously valid ranges unavailable.
- The optional “unprotected gap” mode allocates shadow for the gap itself, which improves compatibility but weakens the intended guard-page semantics.
- The Linux x86_64 mid-memory fallback mutates global layout state (`kMidMemBeg`, `kMidMemEnd`) and assumes later code respects the alternate mapping.

## Test/build signals
- Shadow-reservation success is a startup-critical runtime signal; failures print the expected range and process map for debugging.
- The file has explicit guards for `SANITIZER_FUCHSIA` and Linux-specific fallback behavior, indicating platform matrix testing pressure.
- Verbose mode prints the computed address-space layout, which is a useful validation artifact for integration tests.
