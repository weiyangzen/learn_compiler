# Research: sources/llvm-project/lldb/test/Shell/ScriptInterpreter/Python/Inputs/FormatterBytecode/RigidArrayLLDBFormatterSwift.txt

## Purpose
This Swift snippet embeds the same `RigidArray` LLDB formatter bytecode record as the C version, exercising Swift's section and `@used` mechanisms.

## Important APIs/Data Structures
The snippet is gated by `swift(>=6.3)` and `!objectFormat(Wasm)`. It uses `@section("__DATA_CONST,__lldbformatters")` for Mach-O and `@section(".lldbformatters")` otherwise. The formatter is stored as a fixed tuple of `UInt8` values.

## Control Flow
No runtime execution is needed. The compiler emits the tuple into the formatter section, and LLDB later discovers the record during image inspection.

## Dependencies
It depends on Swift 6.3 section attributes, object-format conditionals, `@used`, and LLDB's formatter bytecode loader. Wasm is excluded because the section mechanism is not expected to match.

## Integration Points
It integrates with Swift formatter-bytecode shell tests and should be semantically equivalent to `RigidArrayLLDBFormatterC.txt`.

## Risks
Tuple length and byte values must stay consistent with the encoded record. Swift version or object-format support changes can alter whether the snippet compiles or emits the section.

## Test and Build Signals
Expected signals are successful Swift compilation under supported versions, object inspection showing the formatter section, and LLDB applying the `RigidArray` bytecode formatter.
