# Research: sources/gcc/zlib/contrib/delphi/readme.txt

## Purpose
This readme explains the updated Delphi `ZLib` interface unit shipped in the contribution, focusing on why Borland's older wrapper should be replaced and what functionality remains missing.

## Important APIs/Data Structures
- Names Delphi wrapper concepts: `TZStreamRec`, `TAlloc`, `TFree`, `zlibAllocMem`, `zlibFreeMem`.
- References zlib-facing symbols such as `zlib_version` and `Z_RLE`.
- Proposes higher-level additions like checksum wrappers, raw deflate support, gzip support, compression-strategy enums, and `TStream` integration.

## Control Flow
The document first states the rationale for the update: Borland's bundled unit tracks zlib 1.0.4 and carries bugs/security issues. It then enumerates concrete modifications made for zlib 1.2.1 compatibility, and closes with a design discussion of missing wrapper functionality that would be needed for ZIP/GZIP/PNG-class use cases.

## Dependencies
- Depends on Delphi/Borland environments and their existing `ZLib` unit conventions.
- Mirrors the C `zlib.h` ABI, especially data type widths and calling conventions.

## Integration Points
- Connects Delphi code to compiled zlib C objects.
- Highlights ABI-sensitive alignment between Delphi declarations and `zlib.h`.
- Suggests future wrapper evolution around file-format and stream abstractions.

## Risks
- The readme is a warning that older Delphi wrappers are unsafe and semantically incomplete.
- Calling-convention and field-width mismatches are explicitly called out as prior bug sources, so ABI drift remains the main risk area.
- The feature gap around raw deflate and gzip implies applications may duplicate logic elsewhere instead of using the wrapper.

## Test/Build Signals
- No explicit automated test is documented here.
- The strongest build signal is successful compilation of zlib C sources with the updated wrapper declarations and C RTL stubs.
- The text implies validation should cover ZIP/GZIP/PNG-adjacent features once the suggested wrappers exist.
