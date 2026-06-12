# Research: sources/llvm-project/bolt/lib/Rewrite/BuildIDRewriter.cpp

## Purpose
`BuildIDRewriter.cpp` implements a metadata rewriter that discovers the ELF GNU build ID, stores its printable value in `BinaryContext`, and patches the emitted binary's build ID by flipping the last bit. This ensures the rewritten binary has a build ID distinct from the input when a build-id note is present.

## Important APIs/Data Structures
The file defines `getPrintableBuildID` and the private final class `BuildIDRewriter`, derived from `MetadataRewriter`. Its state tracks the note `BinarySection`, raw `BuildID` bytes, and optional offset/size of the descriptor inside the section. It overrides `sectionInitializer` and `postEmitFinalizer`. The factory `createBuildIDRewriter` returns the rewriter instance.

## Control Flow
`sectionInitializer` scans every binary section, skips non-note sections, then parses note entries with `DataExtractor` using the binary endianness. For each note it reads name size, descriptor size, type, aligned name, and aligned descriptor. If it finds `ELF::NT_GNU_BUILD_ID` with a `GNU` name and nonempty descriptor, it records the section and descriptor location, converts the bytes to hex, stores the build ID in `BinaryContext`, and stops. Malformed cursor state returns an executable-format error. `postEmitFinalizer` does nothing if no build ID was found; otherwise it XORs the final byte with `1`, adds a one-byte section patch, and logs the patch.

## Dependencies
The implementation depends on BOLT metadata rewriting infrastructure, `BinaryContext`, `BinarySection`, LLVM ELF constants, `DataExtractor`, `alignTo`, `StringRef`, `raw_string_ostream`, and LLVM error handling.

## Integration Points
The factory is used by metadata rewriter registration code outside this file. `sectionInitializer` runs while metadata sections are inspected, allowing the rest of BOLT to know the original file build ID through `BC.setFileBuildID`. `postEmitFinalizer` contributes a section patch after output emission planning, making the rewritten build ID differ without resizing the note.

## Risks
The parser assumes standard ELF note layout and 4-byte alignment. It records only the first GNU build-id note found. Flipping the last bit is minimal and preserves size, but it is not a cryptographic recomputation of build ID content. `BuildIDSize` is recorded but not used by this file. Non-GNU or empty descriptors are ignored. Malformed note sections can fail initialization.

## Test/Build Signals
Tests should cover binaries with `.note.gnu.build-id`, build-id notes under nonstandard section names, no build-id note, malformed/truncated notes, big- and little-endian extraction, printable hex conversion, and emitted one-byte patch location/value. Build signal is successful linkage with metadata rewriter support and ELF/data-extractor APIs.
