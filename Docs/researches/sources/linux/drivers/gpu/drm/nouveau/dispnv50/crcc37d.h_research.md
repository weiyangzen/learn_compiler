# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/crcc37d.h

## Purpose
This header defines the c37d-style CRC notifier buffer layout and shared c37d CRC helper declarations used by GV100 and newer CRC backends.

## Important APIs/Data Structures
- `CRCC37D_MAX_ENTRIES` defines a 2047-entry notifier buffer.
- `CRCC37D_FLIP_THRESHOLD` schedules context flips 30 entries before buffer exhaustion.
- `struct crcc37d_notifier` contains a status word, reserved padding, and an array of `struct crcc37d_entry` records.
- `struct crcc37d_entry` stores status, compositor CRC, RG CRC, two output CRCs, and reserved fields.
- Shared functions include `crcc37d_set_ctx()`, `crcc37d_get_entry()`, and `crcc37d_ctx_finished()`.

## Control Flow
The header does not execute code, but generic and newer CRC implementations use its layout to size notifier memory and to read entries consistently. `crcc57d.c` and `crcca7d.c` reuse the helpers declared here.

## Dependencies
It includes Linux integer types and `crc.h` for `struct nv50_head`, `struct nv50_crc_notifier_ctx`, and source enums.

## Integration Points
`crcc37d.c` implements the declarations. `crcc57d` and `crcca7d` export function tables using this shared layout and helpers while changing only source/context programming where needed.

## Risks
Any layout mismatch corrupts CRC reads because the generic reporter indexes directly into memory-mapped notifier entries. Changing the max entry count requires coordinated flip-threshold and notifier length updates.

## Test/Build Signals
Build signals include all c37d-family CRC backends agreeing on this layout. Runtime signals include correct buffer cycling without overflow before the flip threshold and meaningful RG/output CRC values.
