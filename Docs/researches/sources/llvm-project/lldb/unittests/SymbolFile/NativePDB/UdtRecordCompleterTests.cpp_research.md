# Research: sources/llvm-project/lldb/unittests/SymbolFile/NativePDB/UdtRecordCompleterTests.cpp

## Purpose
This file tests `UdtRecordCompleter::Record::ConstructRecord`, especially reconstruction of anonymous structs and unions from flattened NativePDB member layout information.

## Important APIs/Data Structures
Important structures are `UdtRecordCompleter::Member`, `Member::Kind`, `UdtRecordCompleter::Record`, and `std::unique_ptr<Member>`. `WrappedMember` and `WrappedRecord` provide equality and diagnostic printing for nested member trees. The fixture collects members in bit offsets and sizes, then calls `ConstructRecord`.

## Control Flow
Each test sets the root record kind, collects flat fields with offsets and byte sizes, constructs the nested record, and compares it to an explicitly built expected tree. Cases include anonymous unions inside structs, anonymous structs inside unions, nested union/struct combinations, and deeper mixed layouts.

## Dependencies
The file depends on the NativePDB UDT completer, LLVM string utilities, gtest, and gmock. It references Clang `QualType` and LLDB access flags because the completer stores compiler-facing field metadata even though tests use empty types.

## Integration Points
This protects NativePDB type completion, where PDB field records must be converted into Clang-like record layouts for expression evaluation and variable inspection.

## Risks
The constructor infers nesting from overlapping offsets and sizes, so off-by-one bit ranges can produce a wrong anonymous aggregate tree. The tests intentionally compare structural trees rather than only field counts to catch subtle layout regressions.

## Test/Build Signals
The main signal is equality between constructed and expected `WrappedRecord` trees. Failures indicate a regression in anonymous aggregate grouping, base offset propagation, or member ordering.
