# Research: sources/linux/include/uapi/linux/iso_fs.h

## Purpose
`iso_fs.h` defines UAPI on-disk structure layouts and constants for ISO 9660 and High Sierra CD-ROM filesystem descriptors, path tables, directory records, and block sizing.

## Important APIs/Data Structures
Important structures include `iso_volume_descriptor`, `iso_primary_descriptor`, `iso_supplementary_descriptor`, `hs_volume_descriptor`, `hs_primary_descriptor`, `iso_path_table`, and `iso_directory_record`. Constants define descriptor types, standard IDs (`CD001`, `CDROM`), descriptor field-length macro `ISODCL`, and ISOFS block size/bits.

## Control Flow
Filesystem code scans volume descriptors, checks standard IDs and descriptor type values, reads primary or supplementary descriptors, resolves path table locations, and parses directory records. User-space filesystem tools can use the same layouts when inspecting ISO images.

## Dependencies
The header includes `<linux/types.h>` and `<linux/magic.h>`.

## Integration Points
It integrates with the ISOFS filesystem driver, CD-ROM/image inspection tools, boot media tooling, and code that needs raw ISO 9660 descriptor offsets.

## Risks
The structures model on-disk byte arrays rather than native integers in many fields; consumers must decode endian/decimal encodings according to ISO 9660 rules. Directory records are variable-length, and the `ISODCL` macro encodes inclusive byte positions, which can be misread as C array lengths.

## Test/Build Signals
Build checks should include the header in filesystem parsers. Runtime tests should mount or parse images with primary and supplementary descriptors, validate block-size assumptions at 2048 bytes, and check directory record parsing across variable name lengths.
