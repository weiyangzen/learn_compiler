# Research: sources/llvm-project/lld/test/COFF/pending-comdat.s

## Purpose
Regression test for undefined-symbol diagnostics when a COMDAT section without an associated symbol has been left pending.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -lldmingw`, COMDAT `.linkonce discard`, local section labels, and undefined symbol diagnostics.

## Control Flow
The assembly defines `main` with a call to undefined `other` and also emits a pending discardable data section. The link is expected to fail only with the undefined-symbol diagnostic.

## Dependencies
Uses the MinGW COFF driver mode, COMDAT section bookkeeping, and diagnostic source reporting.

## Integration Points
Covers symbol iteration used while printing undefined-symbol sources after section and COMDAT processing.

## Risks
A stale pending COMDAT entry can crash or contaminate error reporting when LLD walks symbols for diagnostics.

## Test/Build Signals
The only required output is `error: undefined symbol: other`.
