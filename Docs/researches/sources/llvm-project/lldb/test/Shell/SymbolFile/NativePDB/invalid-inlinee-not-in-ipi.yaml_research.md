# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/invalid-inlinee-not-in-ipi.yaml

## Purpose
A hand-authored PDB YAML regression test for an inline-site record whose inlinee type index is outside the IPI stream.

## Important APIs/Data Structures
The key structures are `IpiStream` function IDs, `TpiStream` procedure and pointer types, `DbiStream` module subsections, `InlineeLines`, line tables, and symbol records for `main`, parameters, and locals. The inlinee index is deliberately `0x7FFF0000`.

## Control Flow
`llvm-pdbutil yaml2pdb` converts the YAML into a PDB, then `lldb-test symbols` parses it. FileCheck expects LLDB to build a compile unit and block tree while reporting an inline function-name read error instead of crashing.

## Dependencies
Depends on `llvm-pdbutil`, `lldb-test`, FileCheck, and the YAML PDB schema. No compiler is involved because the PDB stream contents are encoded directly in the file.

## Integration Points
Targets NativePDB error recovery in inline-site decoding and the conversion of malformed CodeView metadata into LLDB compile-unit/block/variable records.

## Risks
Malformed PDB indices can trigger asserts or abort symbol parsing if bounds checks are missing. Diagnostic wording is also part of the check, so error-message churn can affect the test.

## Test/Build Signals
Passing means `lldb-test symbols` emits the `main` function, parameters, and an inline block named with the expected type-index error. Local directives include: # RUN: llvm-pdbutil yaml2pdb %s --pdb=%t; # RUN: lldb-test symbols %t | FileCheck %s The file contains 8 CHECK-related assertion line(s).
