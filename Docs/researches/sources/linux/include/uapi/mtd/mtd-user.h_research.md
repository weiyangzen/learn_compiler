# Research: sources/linux/include/uapi/mtd/mtd-user.h

## Purpose
Provides legacy typedef aliases over `mtd-abi.h` so older MTD userspace source can keep using short `_t` type names.

## Important APIs/Data Structures
- Includes `<mtd/mtd-abi.h>` and aliases `mtd_info_t`, `erase_info_t`, `region_info_t`, `nand_oobinfo_t`, and `nand_ecclayout_t`.
- No new ioctl numbers, enums, or structure layouts are introduced here.

## Control Flow
- There is no runtime control flow; inclusion redirects users to the ABI definitions in `mtd-abi.h`.
- Legacy code compiles against typedef names and then calls the ioctls defined by `mtd-abi.h`.

## Dependencies
- Depends directly on `sources/linux/include/uapi/mtd/mtd-abi.h`.

## Integration Points
- Integrates as a source-compatibility shim for flash utilities that predate direct use of `struct mtd_info_user` names.
- Distribution headers can install this file with `mtd-abi.h` to preserve old build inputs.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Because this is a compatibility wrapper, changing or removing aliases can break old user programs even though no kernel ABI changes.

## Test/Build Signals
- Build signal is old MTD utilities compiling without typedef errors.
- Runtime testing is inherited from `mtd-abi.h`; this header itself has no executable behavior.

