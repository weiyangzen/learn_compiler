# Research: sources/linux/arch/arm/mach-rpc/ecard.h

## Purpose
Defines the on-card header and chunk-directory layouts plus local enums used internally by the RPC expansion-card implementation.

## Important APIs/Data Structures
- `struct ex_ecid` models the external expansion-card identification header bitfields and loader IRQ/FIQ metadata.
- `struct ex_chunk_dir` models a directory entry, with helper macros `c_id()`, `c_len()`, and `c_start()`.
- `card_type_t` and `card_speed_t` encode address-space and IOC-speed choices used by `ecard.c`.

## Control Flow
No executable control flow is present. `ecard.c` reads raw bytes into these structures and uses the helper macros to interpret them while scanning card metadata.

## Dependencies
Internal-only header for `ecard.c`; it deliberately exposes raw layout rather than abstracted helpers.

## Integration Points
Used during card probing, loader/chunk parsing, and address-space selection for RPC expansion devices.

## Risks
Packed hardware/ROM layouts are easy to misread. Any struct-layout or endian assumption mismatch will corrupt card identification and loader offsets.

## Test/Build Signals
Indirect validation comes from successful parsing of real expansion-card headers and chunk directories.
