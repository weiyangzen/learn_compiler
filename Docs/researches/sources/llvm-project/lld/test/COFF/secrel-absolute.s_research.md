# Research: sources/llvm-project/lld/test/COFF/secrel-absolute.s

## Purpose
Confirms that SECREL relocations against absolute symbols are rejected as invalid. The case distinguishes normal output relocations from special CodeView/debug relocation handling tested in nearby PDB fixtures.

## Important APIs/Data Structures
`llvm-mc`, `lld-link`, SECREL relocations, absolute symbols, section-relative address calculation, and FileCheck diagnostics.

## Control Flow
The assembly object contains a section-relative relocation targeting an absolute symbol. After assembly, `lld-link` attempts to produce an executable and must fail during relocation validation rather than inventing a section-relative value.

## Dependencies
Depends on x86_64 COFF relocation parsing, symbol section classification, and validation against symbol storage class/section. No external input fixture is needed.

## Integration Points
Defines the error boundary relative to the tolerated debug-specific absolute relocation cases elsewhere in this group. It protects the ordinary COFF writer path where a SECREL relocation is supposed to identify an offset within a concrete output section.

## Risks
Accepting this relocation would encode a section-relative value for a symbol that has no section, producing nonsensical output. Rejecting it with a vague relocation failure would make object producer bugs harder to diagnose.

## Test/Build Signals
The diagnostic must contain `SECREL relocation cannot be applied to absolute symbols`, and the lit command uses `not lld-link` to require failure.
