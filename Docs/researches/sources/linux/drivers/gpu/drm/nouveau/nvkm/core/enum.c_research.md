# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/enum.c

## Purpose
Provides small helpers for decoding NVKM enum and bitfield tables.

## Important APIs/data structures
Exports `nvkm_enum_find()` and `nvkm_snprintbf()`. Uses arrays of `struct nvkm_enum` and `struct nvkm_bitfield` terminated by NULL names.

## Control flow
`nvkm_enum_find()` scans until a matching value or terminator. `nvkm_snprintbf()` appends names for all set bitfield masks into a caller buffer with spaces between names.

## Dependencies
Depends on core enum header definitions and `scnprintf()`.

## Integration points
Used by diagnostics and register/status decoding throughout NVKM.

## Risks
Bitfield printing truncates to buffer size but always writes a final NUL at current position; callers must provide size at least one. Duplicate masks or missing terminators in tables can produce misleading output.

## Test/build signals
Unit-like validation can use small enum/bitfield tables for found/not-found and truncation cases. Build catches structure definition drift.
