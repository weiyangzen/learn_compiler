# Research: sources/llvm-project/lldb/test/Shell/ScriptInterpreter/Python/Inputs/FormatterBytecode/RigidArrayLLDBFormatterC.txt

## Purpose
This text file is C source snippet data for embedding an LLDB bytecode formatter record for a type named `RigidArray`.

## Important APIs/Data Structures
It defines `FORMATTER_SECTION` as `__DATA_CONST,__lldbformatters` on Apple and `.lldbformatters` elsewhere. `_RigidArray_formatter` is an `unsigned char` array marked `used` and placed in that section. The byte stream records version, type name, flags, and bytecode programs for update, child count, and child access signatures.

## Control Flow
There is no runtime control flow. The linker preserves the section; LLDB discovers the formatter bytes from the object image and interprets the embedded programs when formatting matching values.

## Dependencies
The snippet depends on compiler support for `__attribute__((used, section(...)))` and LLDB's formatter bytecode section reader.

## Integration Points
It pairs with formatter-bytecode tests that compile source containing this snippet and then inspect `RigidArray` values. The section name is the integration contract with LLDB.

## Risks
The binary byte record is positional. Any byte-count mismatch, section typo, or type-name length mismatch can make LLDB ignore or misdecode the formatter.

## Test and Build Signals
Signals include successful compilation on Mach-O and ELF-like targets, the formatter section appearing in the object, and LLDB applying synthetic children to `RigidArray`.
