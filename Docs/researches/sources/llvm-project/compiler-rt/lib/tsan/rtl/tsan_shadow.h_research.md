# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_shadow.h

## Purpose
This header defines the compact shadow-memory cell representation used by TSan to summarize recent accesses and fast thread state. It provides load/store helpers for raw shadow words.

## Important APIs/data structures
`FastState` packs slot id, epoch, and ignore bit into one shadow-sized word. `Shadow` packs access byte mask, slot id, epoch, read/write bit, and atomic bit. Important APIs are `Shadow(FastState, addr, size, typ)`, `GetAccess`, `IsBothReadsOrAtomic`, `IsRWWeakerOrEqual`, `FreedMarker`, `FreedInfo`, `LoadShadow`, and `StoreShadow`.

## Control flow
Instrumentation creates `Shadow` values from a thread's `FastState` and a memory access. Race logic compares new and old shadow cells, decodes address/size/type with `GetAccess`, and uses fast predicates for same-access or weaker/equal access checks. Free handling uses special marker encodings distinct from ordinary accesses.

## Dependencies
It depends on `tsan_defs.h` for `Sid`, `Epoch`, `RawShadow`, access flags, shadow size, and epoch bit widths. The raw load/store helpers use sanitizer atomics through definitions available in the included runtime headers.

## Integration points
The header is consumed by memory access instrumentation, race reporting, sync metadata, and tests in `tsan_shadow_test.cpp`. `tsan_rtl_report.cpp` decodes `Shadow` values when constructing report memory operations.

## Risks
Bit layout is endian-sensitive and performance-critical. `FastState::ignore_accesses_` overlaps with `Shadow` atomic encoding, so callers must respect the documented caveat. Size assumptions are enforced by `static_assert`; changing epoch or slot widths can break the packed format.

## Test/build signals
`tsan_shadow_test.cpp` validates encoding, mapping, and mapping variants. Compile-time `static_assert(sizeof(...) == kShadowSize)` catches layout drift.
