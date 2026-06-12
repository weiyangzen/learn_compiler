# Research: sources/linux/include/linux/efs_vh.h

## Purpose
Defines SGI volume header structures used by EFS-related code to inspect partition and boot metadata stored in a 512-byte on-disk volume header.

## Important APIs/Data Structures
Constants include `VHMAGIC`, `NPARTAB`, `NVDIR`, `BFNAMESIZE`, `VDNAMESIZE`, `SGI_SYSV`, `SGI_EFS`, and `IS_EFS()`. Structures are `volume_directory`, `partition_table`, `volume_header`, and `pt_types`. On-disk numeric fields use big-endian types such as `__be32` and `__be16`.

## Control Flow
Consumers read a volume header, validate `vh_magic`, inspect `vh_pt` partition entries, and use `IS_EFS()` to accept EFS or SysV partition types. Directory entries in `vh_vd` describe boot/header-contained files.

## Dependencies
Relies on Linux endian typedefs provided by the broader kernel include environment; this header itself has no explicit include dependencies.

## Integration Points
Integrates with EFS filesystem and partition probing code that needs IRIX/SGI disk metadata.

## Risks
Endian conversion is mandatory. The layout is fixed-size and intended to match disk format, so padding or field-size changes would corrupt parsing. `IS_EFS()` intentionally treats SGI SysV as EFS for CD-ROM cases.

## Test/Build Signals
Useful signals are EFS mount/probe tests using SGI disk images, validation of magic/checksum handling in users, and sparse/build checks confirming big-endian fields are converted before arithmetic.
