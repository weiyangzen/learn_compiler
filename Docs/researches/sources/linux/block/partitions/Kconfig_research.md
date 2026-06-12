# Research: sources/linux/block/partitions/Kconfig

## Purpose
This Kconfig file defines the block-partition parser configuration matrix. It decides which foreign partition-table readers are built, which advanced options are exposed, and which parser-specific dependencies or defaults apply.

## Important APIs/Data Structures
- The primary toggle is `PARTITION_ADVANCED`, which gates most non-MSDOS partition parsers.
- Per-format options include `ACORN_PARTITION*`, `AIX_PARTITION`, `AMIGA_PARTITION`, `ATARI_PARTITION`, `IBM_PARTITION`, `EFI_PARTITION`, `CMDLINE_PARTITION`, and others used by `partitions/core.c`.
- Some symbols add build-time dependencies or selections, such as `EFI_PARTITION` selecting `CRC32`, `IBM_PARTITION` depending on `S390`, and `LDM_DEBUG` depending on `LDM_PARTITION`.

## Control Flow
- There is no runtime control flow here; Kconfig controls which parser functions are compiled and which `#ifdef CONFIG_*` entries appear in `check_part[]` within `core.c`.
- Defaults are architecture-sensitive for several legacy formats, enabling the parser automatically on historically relevant platforms.

## Dependencies
- Depends on the Kconfig language and the broader block configuration menu.
- Indirectly drives compilation of files listed in `partitions/Makefile` and of conditional code in `check.h` and `core.c`.

## Integration Points
- Each config symbol maps directly to objects in `partitions/Makefile` and to `#ifdef` probes in `partitions/core.c`.
- Help text documents expected platform or on-disk format usage for users configuring kernels.

## Risks
- Misconfigured dependencies can silently remove a needed parser or expose impossible options.
- Probe ordering in `core.c` assumes certain parsers exist before others, so enabling or disabling formats changes runtime detection behavior.

## Test/Build Signals
- Build signals are whether the expected parser objects appear in the final build when symbols are set.
- Validation usually means confirming that enabling a symbol compiles the corresponding parser and allows the kernel to recognize that partition format at boot or rescan time.
