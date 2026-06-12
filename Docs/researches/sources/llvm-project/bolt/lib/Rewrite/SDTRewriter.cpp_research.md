# Research: sources/llvm-project/bolt/lib/Rewrite/SDTRewriter.cpp

## Purpose

`SDTRewriter.cpp` implements a `MetadataRewriter` for SystemTap Statically Defined Tracing markers stored in the ELF `.note.stapsdt` section. Its job is to find SDT note records before CFG construction, mark the referenced NOP instructions/functions so BOLT preserves the probe sites correctly, and then patch each note's PC field to the new emitted address after code layout changes.

## Important APIs and Data Structures

- `SDTRewriter final : public MetadataRewriter` is the file-local implementation registered through `createSDTRewriter(BinaryContext &BC)`.
- `SDTSection` stores the unique `.note.stapsdt` section, or an error state when absent.
- `SDTMarkerInfo` records the original `PC`, `Base`, `Semaphore`, provider string, marker name, argument string, and `PCOffset` inside the note payload.
- `SDTMarkers` is an `unordered_map<uint64_t, SDTMarkerInfo>` keyed by original probe PC.
- `readSection()` parses ELF note entries with `DataExtractor`.
- `preCFGInitializer()` validates and marks referenced NOP instructions before CFG construction.
- `postEmitFinalizer()` installs a `SimpleBinaryPatcher` on the note section and writes new little-endian 64-bit PC values after emission.
- `opts::PrintSDTMarkers` enables diagnostic printing of parsed markers.

## Control Flow

`readSection()` fetches `.note.stapsdt` with `BC.getUniqueSectionByName`. If absent, it returns without changing state. When present, it walks the note buffer, reading `NameSz`, skipping descriptor size, reading the note `Type`, aligning to four bytes, validating type `3` and name `stapsdt`, then parsing the descriptor as three 64-bit addresses followed by provider, name, and args C strings. The offset of the PC field is saved so it can be patched later.

`preCFGInitializer()` calls `readSection()` and iterates over all marker PCs. For each PC it finds the containing `BinaryFunction`, skips functions BOLT will not emit, locates the instruction at `PC - function address`, checks that the instruction exists and is a NOP, annotates the instruction with its offset through `BC.MIB->setOffset`, and marks the function with `setHasSDTMarker(true)`.

`postEmitFinalizer()` is a no-op when no SDT section exists. Otherwise it registers a `SimpleBinaryPatcher`, finds the function containing each original PC, translates the original PC through `BinaryFunction::translateInputToOutputAddress`, and queues a little-endian 64-bit patch at the saved note offset.

`printSDTMarkers()` emits a compact list of marker count and decoded marker fields.

## Dependencies

The file depends on BOLT metadata infrastructure (`MetadataRewriter`, `MetadataRewriters`), core binary structures (`BinaryContext`, `BinaryFunction`, `BinarySection`, `SimpleBinaryPatcher` via included debug/core headers), target instruction helpers through `BC.MIB`, and LLVM support utilities such as `DataExtractor`, command-line options, timers, and error helpers.

It also depends on `RewriteInstance.cpp` indirectly: `RewriteInstance::initializeMetadataManager()` registers this rewriter, `processMetadataPreCFG()` invokes its pre-CFG initializer, and `updateMetadata()` invokes its post-emit finalizer.

## Integration Points

- The rewriter consumes the original `.note.stapsdt` section registered by `RewriteInstance::readSpecialSections()`.
- It integrates with function disassembly by marking probe NOPs before CFG construction, allowing later BOLT stages to preserve/recognize SDT marker sites.
- It integrates with output note rewriting through `BinarySection` patchers. `RewriteInstance::rewriteNoteSections()` applies section patchers when copying note sections into the output.
- Address translation is delegated to the containing `BinaryFunction`, tying marker updates to the final emitted function layout.

## Risks

- The parser assumes 64-bit PC/base/semaphore fields and little-endian patching. Inputs with different SDT encodings would need scrutiny.
- Duplicate marker PCs overwrite previous entries because `SDTMarkers` is keyed only by PC.
- Malformed note sizes are not deeply validated beyond `DataExtractor` offset checks and warnings for unexpected type/name.
- `preCFGInitializer()` rejects missing instructions and non-NOP probe locations. That is correct for expected SDT probe layout, but it turns unusual probe encodings into hard errors.
- If a function is not emitted, its marker is skipped during pre-CFG marking, but the post-emit patch loop still translates only when a containing function exists. Correctness depends on un-emitted functions retaining compatible addresses.

## Test and Build Signals

- Build signal: `createSDTRewriter` must match the factory declaration used by metadata registration.
- Positive runtime signals include `-print-sdt` output showing marker count and decoded provider/name/args values.
- Negative runtime signals include warnings for unexpected SDT note type, empty note name, or non-`stapsdt` note name, and errors for missing or non-NOP instructions at marker PCs.
- Functional tests should verify that `.note.stapsdt` PC fields change to new addresses after function movement, remain coherent for skipped functions, and that BOLT preserves probe NOPs through CFG construction and emission.
