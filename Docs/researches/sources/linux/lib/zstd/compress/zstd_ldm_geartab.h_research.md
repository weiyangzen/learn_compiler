# Research: sources/linux/lib/zstd/compress/zstd_ldm_geartab.h

## Purpose

`zstd_ldm_geartab.h` provides the 256-entry gear hash table used by long distance matching to compute content-defined split points. The table maps each byte value to a 64-bit pseudo-random contribution for rolling hash updates.

## Important APIs/Data Structures

- `ZSTD_ldm_gearTab[256]` is a `static UNUSED_ATTR const U64` table.
- Each input byte indexes this table during gear hash updates in `zstd_ldm.c`.
- The table is internal-header data, not a callable API.

## Control Flow

This file has no executable control flow beyond initialization of the constant table. In `zstd_ldm.c`, the rolling hash update uses:

`hash = (hash << 1) + ZSTD_ldm_gearTab[data[n] & 0xff]`

The LDM splitter compares selected bits of the resulting rolling hash against a stop mask to decide when a split point is found.

## Dependencies

- Includes `../common/compiler.h` for `UNUSED_ATTR`.
- Includes `../common/mem.h` for `U64`.
- Consumers depend on the include guard `ZSTD_LDM_GEARTAB_H`.

## Integration Points

- Used directly by `ZSTD_ldm_gear_reset()` and `ZSTD_ldm_gear_feed()` in `zstd_ldm.c`.
- The statistical distribution of this table affects LDM split frequency and placement, which in turn affects match table density and compression behavior.

## Risks

- Any table value change changes content-defined split positions and can affect compression ratio, speed, and reproducibility.
- The table must contain exactly 256 entries to safely cover all byte values.
- Because it is a header-level `static` object, including it in multiple translation units would duplicate storage; currently it is intended for LDM implementation use.

## Test/Build Signals

- Build should confirm the table compiles in kernel context and `UNUSED_ATTR` suppresses unused warnings if applicable.
- Behavioral tests should treat this table as part of compression determinism: changing it should be expected to alter encoded output for LDM-enabled inputs.
- LDM split-rate tests on representative data can catch accidental table corruption.
