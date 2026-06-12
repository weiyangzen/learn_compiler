# Research: sources/llvm-project/lldb/source/DataFormatters/FormatterBytecode.cpp

## Purpose

`FormatterBytecode.cpp` implements LLDB's embedded formatter bytecode interpreter. It decodes stack-machine instructions from formatter sections, manipulates typed data and control stacks, calls selected `ValueObject` operations, formats strings, and reports typed execution errors.

## Important APIs and Data Structures

- `FormatterBytecode::Interpret(ControlStack &, DataStack &, Signatures)` is the interpreter entry point.
- `DataStackElement` variants include strings, unsigned/signed integers, `ValueObjectSP`, `CompilerType`, and selectors.
- `ControlStack` stores nested bytecode blocks as `StringRef` slices.
- `toString()` overloads stringify opcodes, selectors, signatures, and data stacks for diagnostics.
- `TypeCheck()` helpers validate stack element types for one, two, or three operands.
- `FormatImpl()` implements the `@fmt` selector using LLVM `formatv` parsing.

## Control Flow

`Interpret()` activates the top control block through an LLVM `DataExtractor`, fetches opcodes, logs state, and dispatches on the opcode. Stack operations duplicate, drop, pick, over, swap, and rotate data. Control operations push blocks, conditionally activate or discard blocks, implement if/else, and return. Literal operations decode ULEB/SLEB integers, selectors, and length-prefixed strings.

Arithmetic and comparisons operate on matching signed or unsigned integer operands, with explicit divide/modulo-by-zero and shift checks. `op_call` pops a selector and dispatches to implemented selectors such as summary, child access, parent/type/template argument, synthetic/non-synthetic value, value-as-string/integer/address, cast, clone, strlen, and string formatting. Errors include opcode and selector context.

## Dependencies

The file depends on `FormatterBytecode.h`, `ValueObject`, `ValueObjectConstResult`, `CompilerType`, `Process`, LLDB logging, LLVM `DataExtractor`, `Error`, string/format utilities, and opcode/selector/signature definitions from `FormatterBytecode.def`.

## Integration Points

Embedded bytecode summaries and synthetics loaded by `FormatterSection.cpp` execute through this interpreter. Bytecode selector calls bridge formatter programs to `ValueObject` APIs and process address fixing.

## Risks

The interpreter trusts bytecode structure but must handle malformed blocks through cursor errors. Stack type errors, unsupported opcodes/selectors, null `ValueObjectSP`, and out-of-bounds indices are runtime failures. Arithmetic only supports integer variants. `sel_get_value` constructs a `std::string` from `GetValueAsCString()` without a local null check. Control-stack block slicing and return-address saving are subtle and can misbehave if block lengths are wrong.

## Test/Build Signals

Build signals include generated opcode definitions and DataFormatters compilation. Runtime signals include bytecode summary and synthetic tests, malformed bytecode error tests, arithmetic/control-flow coverage, selector behavior for child/value/type operations, formatter-section loaded bytecode execution, and verbose data-formatter logs.
