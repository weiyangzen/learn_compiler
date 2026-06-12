# Research: sources/gcc/libstdc++-v3/config/os/qnx/qnx6.1/ctype_inline.h

## Purpose
This header provides inline `std::ctype<char>` classification and scanning operations for the QNX 6.1 port. It keeps the common `is` and scan paths cheap while relying on the companion `.cc` file for construction and case conversion.

## Important APIs / Data Structures
- `ctype<char>::is(mask, char) const` performs a single table lookup through `_M_table`.
- `ctype<char>::is(const char*, const char*, mask*) const` fills an output mask vector for a character span.
- `scan_is` and `scan_not` advance through a character range until the requested classification condition changes.
- `_M_table` stores one `mask` value per byte classification slot.

## Control Flow
- Single-character `is` uses an explicit cast to `unsigned char` before indexing, protecting that path from negative indexes.
- The range-form `is` loops from low to high and copies table entries into `__vec`.
- The scan helpers repeatedly call `this->is(...)` and stop on the first matching or non-matching byte.

## Dependencies
- Depends on QNX `ctype_base::mask` and the `_M_table` initialized by the platform `ctype<char>` constructor.
- Included inside libstdc++ locale machinery after `std::ctype<char>` has been declared.

## Integration Points
- Works together with `qnx6.1/ctype_configure_char.cc`, which supplies `_M_table` and the rest of the facet state.
- Serves any libstdc++ component that asks the `ctype<char>` facet to classify or scan byte sequences.

## Risks
- The range-form `is` indexes `_M_table[*__low++]` without an `unsigned char` cast, unlike the single-character overload. On targets where `char` is signed, negative bytes could index before the table.
- The code assumes the classification table is dense for all possible byte values and valid for the facet lifetime.
- Invalid pointer ranges or undersized output buffers are unchecked.

## Test / Build Signals
- Build-time signal is that the header compiles against the QNX facet layout and mask type.
- Runtime signal comes from locale and stream tests that cover classification of bytes above ASCII, where signedness issues are most likely to surface.
- There is no local instrumentation to catch misuse.
