# Research: sources/gcc/libgrust/rustc-lib/core/src/char/decode.rs

## Purpose
This file implements UTF-16 decoding as an iterator. It turns a stream of `u16` code units into `Result<char, DecodeUtf16Error>` values, surfacing unpaired surrogates rather than silently repairing them.

## Important APIs/Data Structures
- `DecodeUtf16<I>` stores the source iterator and a one-element `buf` used to rewind one non-trailing-surrogate code unit.
- `DecodeUtf16Error` stores the offending unpaired surrogate and exposes it via `unpaired_surrogate()`.
- `decode_utf16(iter)` constructs the iterator from any `IntoIterator<Item = u16>`.

## Control Flow
- `next` first consumes a buffered code unit if present, otherwise reads from the underlying iterator.
- Non-surrogate values are immediately converted with `from_u32_unchecked`.
- Trailing surrogates (`0xDC00..=0xDFFF`) are emitted as `Err`.
- Leading surrogates (`0xD800..=0xDBFF`) cause the iterator to read one more unit:
  - EOF produces `Err` for the leading surrogate.
  - A non-trailing second unit is buffered for the next iteration and the leading surrogate becomes `Err`.
  - A valid trailing surrogate is combined into a supplementary-plane scalar and returned as `Ok(char)`.
- `size_hint` returns a conservative lower bound of `low / 2`, because every scalar may consume one or two code units.

## Dependencies
- Uses `crate::fmt` and `super::from_u32_unchecked`.
- The actual Unicode validity work is minimal because UTF-16 structure checking is enough to guarantee a valid scalar before the unsafe conversion.

## Integration Points
- This iterator is re-exported from `char/mod.rs` as part of the stable `char` module API.
- It provides the low-level decoding primitive needed by lossy decoders and UTF-16-consuming text APIs elsewhere in the ecosystem.

## Risks
- Correctness depends on the single-slot `buf` rewind logic; if the second code unit after a lead surrogate is mishandled, the stream can become desynchronized.
- The file intentionally returns errors instead of replacement characters, so callers that want lossy behavior must map errors explicitly.
- Unsafe conversion is only sound because surrogate filtering happens first.

## Test/Build Signals
- The API is stable and has strong doctest examples covering valid pairs, isolated trailing surrogates, isolated leading surrogates, and lossy recovery by mapping errors to `REPLACEMENT_CHARACTER`.
- `DecodeUtf16Error`’s `Display` message includes the raw surrogate code, which is a useful diagnostic contract for downstream tooling.
