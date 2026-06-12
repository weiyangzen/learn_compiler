# Research: sources/llvm-project/lld/test/COFF/reloc-discarded-early2.s

## Purpose
Negative counterpart for early discarded-section relocations, requiring a clear error when debug handling does not suppress the issue.

## Important APIs/Data Structures
`llvm-mc`, `lld-link`, `.drectve`, discarded section relocation diagnostics, and FileCheck.

## Control Flow
The object is assembled and linked without debug mode. The link must fail and report a relocation against a symbol in `.drectve`.

## Dependencies
Depends on directive-section discard logic and relocation validation before final output emission.

## Integration Points
Defines the boundary between tolerated debug-only cases and real invalid relocations from discarded sections.

## Risks
Failing to diagnose this can produce an executable with unresolved or meaningless relocation targets.

## Test/Build Signals
The expected diagnostic is `error: relocation against symbol in discarded section: .drectve`.
