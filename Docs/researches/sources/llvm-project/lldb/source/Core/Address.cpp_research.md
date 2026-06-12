# Research: sources/llvm-project/lldb/source/Core/Address.cpp

## Purpose
Implements LLDB's `Address` abstraction, which can represent raw addresses or section-plus-offset addresses and can resolve, compare, dump, and symbolicate them.

## Important APIs/Data Structures
Key methods include constructors, `ResolveAddressUsingFileSections`, `GetModule`, `GetFileAddress`, `GetLoadAddress`, callable/opcode address helpers, `Dump`, `CalculateSymbolContext*`, comparison helpers/operators, `GetAddressClass`, and `SetLoadAddress`. Static helpers read memory, determine byte order/address size, dereference pointers, dump integers, and read C strings.

## Control Flow
Resolution prefers section lists for file addresses and target section-load lists for load addresses. `Dump` is the central dispatcher: it selects output style, computes file/load addresses, handles fallbacks, resolves symbols and source context, reads data-section contents when possible, and prints detailed symbol/variable context for diagnostic styles. Symbol-context helpers resolve through the owning module when the address has a live section.

## Dependencies
Depends on core module/section/debugger types, symbol files and symbol contexts, target/process memory APIs, ABI lookup, data extraction/dumping utilities, streams, architecture triples, and LLDB address constants.

## Integration Points
Used throughout LLDB wherever addresses are displayed, compared, converted between file/load forms, or resolved to symbols/source. It integrates with `Target::ReadMemory`, `Target::ResolveLoadAddress`, `SectionLoadList`, `Module::ResolveSymbolContextForAddress`, and object-file address classification.

## Risks
The class has subtle semantics around weak section pointers: an expired prior section differs from a raw address. `Dump` can read live process memory and depends on target/module byte order. Cross-module ordering is pointer-based and intentionally not semantically meaningful. Callable/opcode address translation is architecture-specific. The checked-in snippet shows duplicated or unbalanced-looking lines in a few regions, which would be compile risks if active.

## Test/Build Signals
Build requires broad `lldbCore` linkage to symbol, target, host, utility, and demangle support. Tests should cover raw vs section-offset addresses, deleted sections, load/file conversion, symbol and line resolution, dumping all styles with fallbacks, C string and pointer section rendering, MIPS callable address handling, and comparison behavior across modules.
