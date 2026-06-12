# Research: sources/llvm-project/lld/test/ELF/debug-names-bad.s

## Purpose
Validates diagnostics and fallback behavior for malformed input `.debug_names` when lld is asked to synthesize or merge debug names.

## Important APIs/Data Structures
Uses hand-crafted DWARF `.debug_names` data with intentionally invalid fields, plus lld `--debug-names` and `llvm-dwarfdump` verification.

## Control Flow
The test assembles the malformed object, links with debug names enabled, and checks warnings/errors or output behavior defined by the fixture.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points
Covers lld's DWARF v5 name-index parser resilience and diagnostic quality for bad producer input.

## Risks
Bad name indexes should not crash the linker or poison the generated index; overly strict behavior can reject objects that should link with warnings.

## Test/Build Signals
The checked `FileCheck` prefixes in the source define the expected malformed-index diagnostic/output shape.
