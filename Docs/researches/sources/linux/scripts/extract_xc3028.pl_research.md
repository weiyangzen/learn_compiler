# Research: sources/linux/scripts/extract_xc3028.pl

## Purpose
`extract_xc3028.pl` extracts XC2028/XC3028 firmware images from specific Windows driver binaries and writes Linux firmware files `xc3028-v24.fw` and/or `xc3028-v27.fw`.

## Important APIs/data structures
- `verify()` checks input driver MD5 hashes.
- `get_hunk()`, `write_hunk()`, and `write_hunk_fix_endian()` copy binary ranges from the driver.
- `write_le16()`, `write_le32()`, and `write_le64()` emit little-endian metadata.
- `main_firmware_24()` and `main_firmware_27()` contain fixed descriptor tables of firmware type, ID, IF frequency, size, and source offsets.
- `extract_firmware()` selects present source files and output metadata.

## Control flow
The script checks for known driver filenames. For each present driver, it verifies the MD5, opens it as `INFILE`, writes a firmware header with name/version/descriptor count, then emits many hard-coded descriptor records and binary hunks. At the end it prints that firmwares were generated.

## Dependencies
It depends on Perl, `IO::Handle`, `md5sum`, and exact source driver binaries named `UDXTTM6000.sys` and/or `hcw85bda.sys`.

## Integration points
This is a one-off firmware extraction utility for users preparing firmware files for `/lib/firmware`. It is not part of normal kernel compilation.

## Risks
The hard-coded offsets and hashes only match the documented driver versions. `use strict` is disabled, increasing maintenance risk. It prints success even if neither source file exists.

## Test/build signals
Signals include MD5 verification passing, output firmware files created with expected descriptor counts and sizes, and byte-for-byte stable outputs for known input drivers.
