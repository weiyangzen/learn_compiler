# Research: sources/llvm-project/lldb/test/Shell/Symtab/Inputs/symbols.yaml

## Purpose
ELF YAML fixture for symtab tests on AArch64 relocatable object symbols.

## Important APIs/Data Structures
Defines an ELF64 little-endian AArch64 object with `.text` and symbol-table entries including function symbols, bindings, sections, and sizes.

## Control Flow
A parent test materializes the YAML into an object and asks LLDB to enumerate or query symbols. The file itself encodes object metadata directly.

## Dependencies
Depends on LLVM yaml2obj-style tooling and LLDB ELF symbol-table parsing.

## Integration Points
Supplies deterministic ELF symbol data for LLDB symtab tests without a compiler.

## Risks
Symbol ordering, section names, and binding/type fields are the behavioral contract; changing them affects parent FileCheck expectations.

## Test/Build Signals
No local RUN lines; parent tests inspect the resulting object symbol table.
