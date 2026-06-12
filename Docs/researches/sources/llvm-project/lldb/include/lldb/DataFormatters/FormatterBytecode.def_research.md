# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/FormatterBytecode.def

## Purpose
Centralizes X-macro definitions for LLDB formatter bytecode opcodes, selectors, and callable signatures.

## Important APIs/Data Structures
Defines stack/control opcodes, literal opcodes, casts/null checks, arithmetic, bitwise, comparisons, call, value-object selectors, memory-read selectors, formatting selectors, and signatures such as summary, init, child count, child index, child at index, value, and update. `kSignatureCount` is set to 7.

## Control Flow
Including files define `DEFINE_OPCODE`, `DEFINE_SELECTOR`, or `DEFINE_SIGNATURE` before including this file to generate enums, tables, string conversions, or dispatch code.

## Dependencies
No direct runtime dependencies; it relies on preprocessor include context.

## Integration Points
Included by `FormatterBytecode.h` and implementation code that interprets embedded formatter bytecode from modules.

## Risks
Numeric IDs are bytecode ABI. Reordering or changing existing IDs would break embedded formatter sections.

## Test/Build Signals
Tests should decode every opcode/selector/signature, verify string mappings, and run bytecode snippets for stack, arithmetic, selector, and signature paths.
