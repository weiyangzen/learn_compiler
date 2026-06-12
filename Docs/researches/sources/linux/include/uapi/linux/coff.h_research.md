# Research: sources/linux/include/uapi/linux/coff.h

## Purpose
This header documents the Linux UAPI representation of i386 COFF object/executable file structures, including byte-order access macros and headers for files, optional a.out data, sections, line numbers, symbols, auxiliary entries, shared libraries, and relocations.

## Important APIs/Data Structures
Important macros are `COFF_SHORT_L`, `COFF_LONG_L`, `COFF_SHORT_H`, `COFF_LONG_H`, `COFF_SHORT`, `COFF_LONG`, and `COFF_I386BADMAG`. Data structures include `struct COFF_filehdr`, `COFF_AOUTHDR`, `struct COFF_scnhdr`, `struct COFF_slib`, `struct COFF_lineno`, `struct COFF_syment`, `union COFF_auxent`, and `struct COFF_reloc`.

## Control Flow
There is no runtime control flow. Loaders or parsers read byte arrays from a COFF file, use the endian macros to decode numeric fields, validate the file header magic, then walk optional headers, sections, symbols, auxiliary entries, and relocation records.

## Dependencies
The header is standalone and deliberately stores numeric fields as character arrays to avoid compiler alignment and endian assumptions.

## Integration Points
It integrates legacy COFF binary loaders, object-file inspection tools, and compatibility code that understands Linux i386 COFF.

## Risks
The primary risks are binary layout drift, accidental native-endian struct interpretation, and assuming a fixed optional-header size instead of using `f_opthdr`. The header notes that only part of the full COFF model may be used by loaders.

## Test/Build Signals
Build signals are successful parser/loader compilation. Test signals include correct magic rejection, section offset decoding, symbol-table traversal with 18-byte entries, and relocation decoding from known COFF fixtures.
