# Research: sources/llvm-project/lld/MachO/Sections.h

## Purpose
`Sections.h` declares the Mach-O section classification helper namespace. It currently exposes a single function for deciding whether a section should be treated as code.

## Important APIs/Data Structures
- `lld::macho::sections::isCodeSection(llvm::StringRef name, llvm::StringRef segName, uint32_t flags)` classifies a section by name, segment name, and Mach-O flags.
- The API is intentionally value-based, so callers do not need a full `InputSection` or `OutputSection` object to ask the question.

## Control Flow
The header only declares the classifier. Callers pass section identity and flag bits, and the implementation decides based on Mach-O type, attributes, and recognized names.

## Dependencies
- Includes LLVM `StringRef`.
- Avoids including heavier Mach-O section classes, keeping the helper lightweight.

## Integration Points
- Output segment ordering, synthetic metadata generation, and code-layout decisions can share the same code-section predicate.
- The helper bridges raw Mach-O flag/name data and higher-level linker layout choices.

## Risks
- A single shared predicate means any broadening or narrowing affects all consumers at once.
- Since the API accepts raw `uint32_t flags`, callers must pass full Mach-O section flags rather than already-masked values.

## Test/Build Signals
- Build failures catch signature mismatches in consumers.
- Behavioral tests are in consumers: code-section ordering, function-start metadata, and data-in-code metadata.
