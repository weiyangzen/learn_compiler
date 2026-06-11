# Research: sources/llvm-project/llvm/include/llvm/ADT/Bitfields.h

Source group: `group-006150-cd513295ff4b`
Grouped report: `Docs/researches/groups/group-006150-cd513295ff4b_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/Bitfields.h`
Purpose: typed utilities for packing and unpacking fields inside unsigned integer storage without C++ bitfield layout ambiguity.

Important symbols/configuration:
- `Bitfield::Element<T, Offset, Size, MaxValue>` describes one packed field.
- `bitfields_details::Impl<Bitfield, StorageType>` computes masks, validates ranges, updates storage, and extracts values.
- Supports unsigned/signed integers, unsigned enums, and `bool`; enum max value must be supplied.
- Helpers `get`, `set`, `test`, `isOverlapping`, and `areContiguous`.

Dependencies:
- Uses `MathExtras` for masks and sign extension, plus standard type traits and limits.

Integration role:
- Useful for explicit ABI-stable layouts, packed metadata, instruction encoding/decoding, and compact tagged integers.

Risks:
- Storage type must be unsigned, enforced at compile time.
- Signed extraction relies on `SignExtend64`, so bitfield widths must fit supported assumptions.
- Runtime `assert` guards out-of-range values; release builds rely on callers respecting contracts.

Study notes:
- This is a safer, deterministic alternative to native C++ bitfields.
- The separation between public `Element` description and private `Impl` is the core pattern.
