# Research: sources/llvm-project/lldb/source/DataFormatters/CXXFunctionPointer.cpp

## Purpose

`CXXFunctionPointer.cpp` implements a summary provider for C++ function pointers and vtable entries. It resolves load addresses to symbolic descriptions and handles pointer-authenticated code addresses by asking the process ABI to strip/fix code address bits.

## Important APIs and Data Structures

- `formatters::CXXFunctionPointerSummaryProvider()` is the exported summary callback.
- It reads `ValueObject::GetPointerValue()` and branches on `AddressType`.
- It uses `ExecutionContext`, `Target::ResolveLoadAddress()`, `Process::GetABI()`, `ABI::FixCodeAddress()`, and `Address::Dump()`.
- Output is accumulated in `StreamString` before being written to the provided `Stream`.

## Control Flow

The provider ignores null and invalid pointer values. For load addresses, it resolves the address in the target if sections are loaded. If no section is found, it asks the process ABI to fix the code address; when the fixed address resolves to a section, it prints the actual fixed address prefix and uses that resolved address for the symbolic dump. Valid resolved addresses are dumped with resolved-description style. Vtable entries are printed without wrapping parentheses; other values are wrapped.

## Dependencies

The file depends on `ValueObject`, `Target`, `SectionLoadList`, `ABI`, `Address`, `ExecutionContext`, `Stream`, address-type enums, and architecture address size.

## Integration Points

This provider is installed by data-formatting categories for function pointer-like values. It integrates with target loaded-section state, ABI plugins, process state, and `Address` symbolic dumping.

## Risks

Only load addresses are resolved; file and host addresses are ignored. ABI address fixing is only attempted after an initial resolution failure, so unusual targets must report sections consistently. A missing target, process, or ABI reduces output to no summary. Pointer-authentication output includes both raw and fixed notions, which must remain clear for users.

## Test/Build Signals

Build signals include formatter helper compilation with target and ABI headers. Runtime signals include summaries for resolved function pointers, vtable entries without parentheses, unresolved pointers returning false, and pointer-authenticated function pointers showing a fixed address plus symbol description.
