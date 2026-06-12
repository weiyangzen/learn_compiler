# Research: sources/llvm-project/lld/MachO/Sections.cpp

## Purpose
`Sections.cpp` implements a small classifier that identifies Mach-O sections containing code. The result is used by layout and metadata generation to keep executable sections together and to collect code-only tables such as function starts or data-in-code entries.

## Important APIs/Data Structures
- `sections::isCodeSection(StringRef name, StringRef segName, uint32_t flags)` is the only public function implemented here.
- It inspects Mach-O section type bits via `sectionType(flags)`.
- It checks user attributes through `flags & SECTION_ATTRIBUTES_USR`.
- It recognizes regular/coalesced sections with `S_ATTR_PURE_INSTRUCTIONS` and selected `__TEXT` section names: `__textcoal_nt` and `__StaticInit`.

## Control Flow
The classifier first rejects sections whose type is neither `S_REGULAR` nor `S_COALESCED`. It then accepts sections whose user attributes are exactly `S_ATTR_PURE_INSTRUCTIONS`. If not accepted by attributes, it accepts specific section names only when the segment is `__TEXT`; otherwise it returns false.

## Dependencies
- Includes `Sections.h` for the declaration.
- Includes `InputSection.h` for Mach-O section-name helpers and flag utilities.
- Includes `OutputSegment.h` for `segment_names::text`.
- Uses LLVM `StringSwitch` and Mach-O constants.

## Integration Points
- `OutputSegment.cpp` uses this classifier to keep code sections contiguous in `__TEXT`, which affects thunk calculations.
- Synthetic metadata generation uses code-section detection for function-start and data-in-code tables.
- Any new Mach-O code section naming convention needs to be reflected here if attributes alone are insufficient.

## Risks
- The attribute check requires equality with `S_ATTR_PURE_INSTRUCTIONS`, not just presence of that bit; combined user attributes may be rejected.
- Name-based fallback is limited to known `__TEXT` sections, so new code-like sections without pure-instruction attributes may not be recognized.
- Misclassification can affect branch-range thunk layout or omit symbols from code-specific metadata.

## Test/Build Signals
- Unit or linker tests should cover pure-instruction, coalesced, `__textcoal_nt`, `__StaticInit`, and non-code regular sections.
- End-to-end tests for function-starts, data-in-code, and text-section ordering indirectly validate this classifier.
