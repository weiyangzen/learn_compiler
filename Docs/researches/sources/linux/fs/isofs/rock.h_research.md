# Research: sources/linux/fs/isofs/rock.h

## Purpose
This header defines the packed on-disk structures and bit flags for SUSP/Rock Ridge records used by `rock.c`.

## Important APIs and Data Structures
It defines structures for `SP`, `CE`, `ER`, `RR`, `PX`, `PN`, `SL`, `NM`, `CL`, `PL`, `TF`, and Linux-specific `ZF` records. `struct rock_ridge` contains the common signature, length, version, and a union of record payloads. Flags include `TF_CREATE`, `TF_MODIFY`, `TF_ACCESS`, `TF_ATTRIBUTES`, `TF_LONG_FORM`, and `RR_PX`, `RR_PN`, `RR_SL`, `RR_NM`, `RR_CL`, `RR_PL`, `RR_RE`, `RR_TF`.

## Control Flow
The header has no runtime flow. Its packed structure definitions drive signature-specific parsing and minimum-size validation in `rock.c`.

## Dependencies
It relies on fixed-width Linux integer types and packed layout matching the on-disk Rock Ridge/SUSP format.

## Integration Points
Only Rock Ridge parsing code should interpret these structures directly. `rock.c` uses the payload fields to update VFS inode state, names, symlink contents, and compressed-file metadata.

## Risks
Because these are on-disk packed structures, padding or type changes would break parsing. Flexible/counted array members must be treated with explicit length checks before access.

## Test and Build Signals
Build validates structure references in `rock.c`. Runtime signals come from Rock Ridge images that exercise each record type and corrupt images that verify bounds checks.
