# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/Breakpad/Inputs/basic-elf.yaml

## Purpose
This YAML builds a minimal x86_64 ELF executable that can receive Breakpad symbol information in LLDB tests.

## Important APIs/Data Structures
It defines an `!ELF` object with `FileHeader`, two executable sections `.text1` and `.text2`, and a `PT_LOAD` program header spanning both sections.

## Control Flow
There is no executable instruction content in the fixture. The control path is test-driven: `yaml2obj` creates the ELF file, then LLDB attaches Breakpad symbols to its address ranges.

## Dependencies
It depends on LLVM's ELF YAML schema and `yaml2obj`. Breakpad tests depend on the image base `0x400000` matching the `.syms` data used by companion tests.

## Integration Points
It integrates with Breakpad symbol-file tests for symbol table and line table behavior on ELF targets.

## Risks
Changing section addresses or sizes can desynchronize expected Breakpad symbol ranges. Lack of code bytes is intentional; consumers should not require real instructions.

## Test and Build Signals
Expected signals are successful `yaml2obj` conversion and LLDB accepting Breakpad symbols for addresses within `.text1` and `.text2`.
