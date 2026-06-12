# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/Inputs/s_constant.s

## Purpose
This assembly fixture emits many CodeView `S_CONSTANT` records to support NativePDB tests for constant symbol parsing and display.

## Important APIs/data structures
The file contains `.debug$S` and `.debug$T` sections with `S_COMPILE3`, procedure/local records, and numerous `S_CONSTANT` records, plus `.rdata` and directive sections.

## Control flow
Consumer tests assemble and link this file to create a PDB or executable with deterministic constant records.

## Dependencies
It depends on COFF assembly support, CodeView record encoding, and downstream NativePDB tests.

## Integration points
It targets LLDB NativePDB parsing of CodeView constants, type references, and symbol streams.

## Risks
The record stream is offset-sensitive; changing payload lengths, alignment, or type indices can make constants unreadable or mis-typed.

## Test/build signals
Validation is indirect through consumers that inspect constant symbols and expect the encoded names/values/types to be available.
