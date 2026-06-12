# Research: sources/gcc/zlib/contrib/minizip/MiniZip64_info.txt

## Purpose
- This text file is the high-level design and release note for MiniZip 1.1 with Zip64 support.
- It explains the motivation for the branch, outlines the major functional additions, and records attribution for the contributors involved in Zip64 and BZip2 support.

## Important APIs/Data Structures
- The document names the major surface changes rather than C symbols: Zip64 support in unzip and zip, BZip2 support, and compatibility-preserving refactoring from MiniZip 1.0.
- It also names the external Zip App Note and diagnostic tooling used during development, which are conceptual dependencies for the format work.

## Control Flow
- The text moves from introduction, to background on Even Rouault and Mathias Svensson's Zip64 work, to a bullet list of functional changes, and finally to credits and references.
- It is descriptive documentation, not executable logic, but it captures the intended direction of the code in the listed MiniZip sources.

## Dependencies
- The document explicitly ties Zip64 work to PKWARE's APPNOTE and notes that BZip2 compression support requires the BZip2 library and `HAVE_BZIP2`.
- It also references an external Zip-layout inspection tool used for debugging archive headers, indicating how maintainers validated format-level behavior.

## Integration Points
- This file connects the listed MiniZip sources to the broader ecosystem by describing compatibility goals with MiniZip 1.0 and the upstream Zip file specification.
- It explains why `unzip.c`, `zip.c`, and the demos gained 64-bit file-position support without intentionally breaking older users.

## Risks
- Because it is prose, not an enforced contract, some details can drift from the actual code if the implementation evolves without updating the document.
- The note emphasizes compatibility but does not enumerate edge cases, so users still need code-level validation for large archives and optional BZip2 behavior.

## Test/Build Signals
- The file is the clearest non-code signal that this MiniZip branch expects Zip64 and optional BZip2 support.
- Its credits and change summary provide maintainers with a map of which files likely contain the corresponding behavior additions.
