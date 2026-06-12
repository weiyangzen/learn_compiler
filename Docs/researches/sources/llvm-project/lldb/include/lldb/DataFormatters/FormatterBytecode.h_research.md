# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/FormatterBytecode.h

## Purpose
Declares the bytecode interpreter interface used by embedded LLDB data formatters.

## Important APIs/Data Structures
`FormatterBytecode` defines `DataType`, generated `OpCodes`, `Selectors`, and `Signatures`, plus `ControlStack`, `DataStackElement`, and `DataStack`. `DataStack` stores strings, integers, `ValueObjectSP`, `CompilerType`, and selectors with typed pop helpers. `Interpret` executes a control stack against a data stack and signature. `toString` overloads render enum names.

## Control Flow
Consumers load bytecode into a control stack, seed a data stack, choose a signature, then call `Interpret`. Operations mutate stacks and can dispatch selectors against value objects or target memory.

## Dependencies
Uses `TypeSummary`, `CompilerType`, `ValueObjectSP`, LLVM `StringRef` and `Error`, `std::variant`, and `FormatterBytecode.def`.

## Integration Points
Used by `BytecodeSummaryFormat` and bytecode-backed synthetic children loaded from formatter sections.

## Risks
Typed `Pop` assumes the stack top has the requested variant alternative. Bytecode execution needs bounds, type, and memory-read error handling.

## Test/Build Signals
Tests should verify enum generation, stack operations, error propagation, malformed bytecode, and each supported summary/synthetic signature.
