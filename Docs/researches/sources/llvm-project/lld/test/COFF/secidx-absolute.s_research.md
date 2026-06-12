# Research: sources/llvm-project/lld/test/COFF/secidx-absolute.s

## Purpose
Verifies that section-index relocations against absolute symbols resolve to one past the last real output section index.

## Important APIs/Data Structures
`llvm-mc`, `lld-link`, `llvm-readobj --sections --section-data`, `.secidx`-style relocation behavior, and absolute symbols.

## Control Flow
The object is linked into an executable, and `.rdata` bytes are inspected. With `.text` and `.rdata` as real sections, the absolute section index resolves to `3`.

## Dependencies
Uses COFF relocation lowering, output section numbering, and absolute-symbol handling.

## Integration Points
Documents COFF compatibility behavior for debug/load-config metadata that may encode section indices for absolute symbols.

## Risks
Returning zero or an existing section index would misrepresent absolute symbols to consumers of section-index data.

## Test/Build Signals
The `.rdata` section data must contain `0300` and no extra output sections.
