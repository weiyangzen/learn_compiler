# Research: sources/llvm-project/lld/MachO/Relocations.cpp

## Purpose
`Relocations.cpp` implements helper behavior for Mach-O relocations: resolving a relocation's referent to an input section or string, validating symbol attributes against relocation attributes, mapping output-buffer offsets back to input sections for diagnostics, and reporting relocation range errors.

## Important APIs/Data Structures
- `Relocation::getReferentInputSection()` returns the `InputSection` behind a `Defined` symbol referent or direct section referent.
- `Relocation::getReferentString()` extracts cstring data from direct `CStringInputSection` referents, defined symbols in cstring sections, or null-terminated strings in concat sections.
- `validateSymbolRelocation()` checks target relocation attributes, currently ensuring TLV relocations reference thread-local symbols and non-TLV relocations do not.
- `offsetToInputSection()` performs a diagnostic-only linear search through `outputSegments`, `OutputSection`s, and `ConcatInputSection`s to translate an output buffer offset into an input section-relative offset.
- `reportRangeError()` overloads produce diagnostics for relocations or symbol-level diagnostics.
- `invalidRelocAttrs` provides a named invalid relocation-attribute record.

## Control Flow
Relocation consumers call validation before applying relocation semantics. On range failure, the reporting path computes the output-buffer offset relative to `in.bufferStart`, maps it back to an input section when possible, formats the target relocation name, and emits an error with range bounds and optional symbol hint.

## Dependencies
- Includes `Relocations.h`, `ConcatOutputSection.h`, `Symbols.h`, `SyntheticSections.h`, and `Target.h`.
- Uses global `target` relocation attributes and global `outputSegments`.
- Uses `in.bufferStart` from synthetic-section state for diagnostics.
- Uses `lld/Common/ErrorHandler.h` for `error()`.

## Integration Points
- Target-specific relocation writers use `checkInt()`, `checkUInt()`, and range diagnostics declared in the header and implemented here.
- Input parsing and relocation scanning use `validateSymbolRelocation()` to reject mismatched TLV/non-TLV references.
- Objective-C method-list and cstring handling can use `getReferentString()` to turn relocations back into method or literal strings.
- Diagnostics become more actionable because relocation errors can be traced to input-section source locations.

## Risks
- `offsetToInputSection()` assumes the failing offset belongs to a `ConcatOutputSection`; it casts accordingly and is intended only for error paths.
- `getReferentString()` asserts on unsupported referent shapes; callers must restrict use to cstring/concat string references.
- Validation is currently narrow; target-specific code must still enforce size, PC-relative, addend, and range rules.
- The static size assertion highlights memory pressure: relocation representation changes can materially affect linker memory use.

## Test/Build Signals
- Relocation range tests should assert diagnostics include source locations and referenced symbols when available.
- TLV relocation tests should cover both invalid non-TLV targets and invalid TLV-target use by non-TLV relocation types.
- Tests involving Objective-C selector/method metadata or cstring references indirectly exercise `getReferentString()`.
