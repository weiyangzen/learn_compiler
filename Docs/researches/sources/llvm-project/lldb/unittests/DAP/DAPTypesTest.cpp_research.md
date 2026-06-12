# Research: sources/llvm-project/lldb/unittests/DAP/DAPTypesTest.cpp

## Purpose
This file validates DAP-specific LLDB extension types, especially JSON round-trip behavior for source and symbol metadata and bit-packed variable-reference encoding. It protects fields used by the DAP adapter beyond the base DAP protocol structures.

## Important APIs/data structures
The test covers `SourceLLDBData`, `PersistenceData`, `Symbol`, `var_ref_t`, and `ReferenceKind` values such as temporary, permanent, and invalid. It uses `roundtripJSON`, LLDB symbol type `eSymbolTypeTrampoline`, and `var_ref_t::k_invalid_var_ref`/`k_no_child`.

## Control flow
`SourceLLDBData` stores persistence data, round-trips it through JSON, and compares module path and symbol name. `DAPSymbol` populates all symbol fields, round-trips, and compares each field. `DAP_var_ref_t` constructs references from raw masked integers and from reference/kind pairs, then verifies encoded integer, unmasked reference, and kind decoding.

## Dependencies
The file depends on `Protocol/DAPTypes.h`, `TestingSupport/TestUtilities.h`, LLDB public enumerations, LLVM expected/error test support, and gtest.

## Integration points
These types integrate LLDB-specific state with DAP responses and variable storage. `var_ref_t` is shared with variable/scopes handling and protocol serialization, so bit layout compatibility is important.

## Risks
The tests verify representative bit masks but do not exhaust the full reference range or overflow behavior. JSON round trips cover populated objects but not missing or malformed input for `SourceLLDBData` and `Symbol`.

## Test/build signals
Passing tests signal stable JSON mappings and variable-reference bit encoding. Failures may reveal protocol schema drift, enum conversion changes, or incompatible `var_ref_t` mask changes.
