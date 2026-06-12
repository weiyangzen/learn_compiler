# Research: sources/linux/drivers/mtd/spi-nor/sfdp.h

## Purpose

`sfdp.h` defines the SPI NOR private constants and wire-format structures needed to parse JEDEC SFDP Basic Flash Parameter Tables and parameter headers. It is the shared vocabulary between the SFDP parser and fixup hooks that inspect BFPT contents.

## Important APIs/Data Structures

- Revision constants: `SFDP_JESD216_MAJOR`, `SFDP_JESD216_MINOR`, `SFDP_JESD216A_MINOR`, and `SFDP_JESD216B_MINOR`.
- Index/helper macros: `SFDP_DWORD(i)` converts 1-based BFPT dword numbers to C indexes, and `SFDP_MASK_CHECK()` tests compound capability masks.
- `BFPT_DWORD_MAX`, `BFPT_DWORD_MAX_JESD216`, and `BFPT_DWORD_MAX_JESD216B` describe BFPT length boundaries.
- `struct sfdp_bfpt` stores up to 20 BFPT dwords.
- BFPT bit masks define address-byte support, fast read support, page-size field, quad-enable requirement encodings, 4-byte address-mode methods, software reset support, octal read settings, 8D command extension, and byte-order swap.
- `struct sfdp_parameter_header` represents an 8-byte SFDP parameter-header entry with table ID, version, length, pointer, and ID MSB.

## Control Flow

The header has no executable flow. `sfdp.c` uses these definitions while reading BFPT data, choosing revision-specific parse boundaries, deriving address width, selecting quad-enable routines, and interpreting 4-byte addressing and octal/DTR properties. Manufacturer fixups also use these masks to detect broken or variant BFPT contents.

## Dependencies

The macros depend on Linux bit helpers such as `BIT()` and `GENMASK()` being available through including files. `core.h` includes this header before declaring fixup signatures that reference `struct sfdp_bfpt` and `struct sfdp_parameter_header`.

## Integration Points

- Directly included by `core.h`, making these BFPT types visible to all manufacturer fixup files.
- Used by `sfdp.c` for parser implementation and by vendor files such as GigaDevice, ISSI, and Macronix for BFPT-based corrections.
- The QER constants map directly to quad-enable helper choices implemented in `core.c`.

## Risks

- Incorrect bit masks or shifts would corrupt parsed flash parameters globally.
- `SFDP_DWORD(i)` assumes callers use JEDEC’s 1-based dword numbering; passing a zero or already-adjusted index would underflow logically.
- Revision constants are used to gate parser behavior; mismatches can skip valid fields or read fields not present in older tables.
- The header captures only fields needed by this driver subset; unsupported SFDP fields require careful additions to avoid changing existing parse behavior.

## Test/Build Signals

- Build validates all parser and fixup references to BFPT masks and structs.
- Runtime SFDP parsing across JESD216, rev A/B/C/D parts should confirm that address width, QER, page size, reset, 4-byte mode, and octal fields are interpreted correctly.
- Vendor fixup tests should exercise BFPT mask checks against known table contents.
