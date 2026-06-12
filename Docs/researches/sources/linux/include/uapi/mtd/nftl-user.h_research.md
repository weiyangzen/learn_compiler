# Research: sources/linux/include/uapi/mtd/nftl-user.h

## Purpose
Defines the legacy NFTL on-flash metadata structures and constants for NAND Flash Translation Layer users. It is used to parse media headers, block control information, erase marks, sector status values, and zone health state.

## Important APIs/Data Structures
- `struct nftl_bci`, `nftl_uci0`, `nftl_uci1`, `nftl_uci2`, `union nftl_uci`, and `struct nftl_oob` describe per-block OOB metadata.
- `struct NFTLMediaHeader` describes the media unit layout and erase-zone map.
- `ERASE_MARK`, `SECTOR_FREE`, `SECTOR_USED`, `SECTOR_IGNORE`, `SECTOR_DELETED`, `FOLD_MARK_IN_PROGRESS`, and `ZONE_*` constants encode on-flash state.

## Control Flow
- The header has no functions; tooling reads the media header, then interprets OOB control information for each erase unit.
- Sector state transitions are represented by marker values rather than function calls, and folding status is discovered from `FOLD_MARK_IN_PROGRESS`.

## Dependencies
- Includes `<linux/types.h>` for fixed-width UAPI integer types.

## Integration Points
- Works with raw MTD/OOB reads from the MTD ABI and legacy NFTL-aware repair or inspection utilities.
- The layout must match kernel NFTL code and historical media written by prior kernels or boot firmware.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- `MAX_ERASE_ZONES` and the media header's fixed arrays constrain valid media geometry.
- Misinterpreting sector/zone markers can cause data recovery tools to resurrect deleted or invalid sectors.

## Test/Build Signals
- Build signal is successful inclusion by legacy MTD utilities.
- Runtime signal is correct decoding of known NFTL images, especially erase marks and zone bad-block status.

