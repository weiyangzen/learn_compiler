# Research: sources/gcc/libstdc++-v3/config/os/tpf/ctype_base.h

## Purpose
This header defines the TPF-specific `std::ctype_base` mask mapping used by libstdc++ locale facets. It adapts `std::ctype<char>` to the bit assignments exported by TPF `ctype.h`.

## Important APIs / Data Structures
- `struct ctype_base` packages all classification masks expected by `std::ctype`.
- `typedef unsigned short mask` fixes the size of the classification entries.
- `typedef const int* __to_type` matches the TPF translation table element pointer type.
- Constants such as `upper`, `lower`, `alpha`, `digit`, and `blank` map to `_ISupper`, `_ISlower`, `_ISalpha`, `_ISdigit`, and `_ISblank`.

## Control Flow
- This file has no runtime control flow.
- It declares compile-time constants and combinations such as `graph = _ISalpha | _ISdigit | _ISpunct`.
- `blank` is gated on C++11 support.

## Dependencies
- Depends on TPF libc providing the `_IS*` classification macros with the expected meaning and bit width.
- Depends on downstream facet code treating `mask` as `unsigned short`.

## Integration Points
- Used by `tpf/ctype_inline.h` and `tpf/ctype_configure_char.cc`.
- Influences all TPF `std::ctype<char>` classification and scanning behavior in libstdc++.

## Risks
- Header drift in the target libc would silently desynchronize libstdc++ classification semantics.
- `mask` width and `__to_type` are ABI-relevant and must stay aligned with the target's actual tables.
- Composite mask definitions rely on the host macros remaining orthogonal enough for bitwise composition.

## Test / Build Signals
- Build-time signal is successful compilation against TPF headers exposing `_IS*` names.
- Runtime signal comes from locale and iostream tests that exercise classification behavior.
- There are no static assertions to validate that the target macros still have the assumed values.
