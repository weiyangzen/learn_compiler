# Research: sources/llvm-project/lld/test/COFF/reloc-oob.yaml

## Purpose
Checks lightweight bounds validation for COFF relocations whose offsets point beyond their parent section. It is a malformed-object test rather than a semantic relocation test.

## Important APIs/Data Structures
`yaml2obj`, `lld-link`, COFF relocation records, section virtual/raw sizes, symbol references, and FileCheck diagnostics.

## Control Flow
The YAML object encodes a relocation with an offset outside the owning section's contents. `yaml2obj` materializes the malformed object and `lld-link` is expected to reject it before output writing or relocation application can proceed.

## Dependencies
Depends on COFF YAML conversion, relocation table parsing, section-bound calculation, and LLD input validation. The test intentionally avoids assembler behavior so the invalid relocation can be expressed directly.

## Integration Points
Protects the generic COFF relocation scanner from trusting malformed object-file offsets. This is part of LLD's object-file hardening surface, shared by normal code/data relocations and debug or metadata relocations that are parsed from the same COFF tables.

## Risks
Without bounds checks, malformed inputs could trigger out-of-range reads, corrupt relocation application, or produce misleading downstream diagnostics. Overly broad validation could also reject edge-case but valid relocations, so the exact diagnostic anchors the intended failure mode.

## Test/Build Signals
The required diagnostic is `error: relocation points beyond the end of its parent section`. Lit uses `not lld-link` so success means the invalid object failed in the expected way.
