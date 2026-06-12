# Research: sources/llvm-project/bolt/test/X86/Inputs/plt-sec.yaml

## Purpose
This YAML object fixture describes a dynamically linked x86-64 executable with a `.plt.sec` section. It verifies BOLT support for modern split PLT layouts.

## Important APIs/Data Structures
The file is a `!ELF` `ET_EXEC` document with program headers, dynamic sections, relocations, and symbols. Important sections include `.dynsym`, `.dynstr`, `.rela.dyn`, `.rela.plt`, `.plt`, `.plt.sec`, `.text`, `.got`, and `.got.plt`. Symbols include `_start`, `main`, `foo`, `puts`, `__libc_start_main`, and standard linker-generated data symbols.

## Control Flow
Runtime control starts at the executable entry and reaches startup code, `main`, and `foo`, while imported calls are routed through `.plt` and `.plt.sec` stubs. BOLT reconstructs function control flow from `.text` while recognizing PLT sections as special linker-generated code.

## Dependencies
The fixture depends on LLVM `yaml2obj`, ELF64 dynamic linking metadata, x86-64 relocation types, and BOLT's ELF reader. It models libc dependencies including `puts` and `__libc_start_main`.

## Integration Points
This file integrates with BOLT's split-PLT recognition, relocation preservation, symbol-table interpretation, and executable section filtering. It pairs with `.plt.got` and mold fixtures to cover several PLT variants.

## Risks
If `.plt.sec` is parsed as normal code, BOLT may attempt unsafe optimizations on resolver stubs. Incorrect relocation preservation can make imported calls fail after rewriting despite valid local function layout.

## Test/Build Signals
Signals are successful YAML-to-ELF generation, BOLT diagnostics showing proper PLT handling, retained dynamic relocations, and rewritten output that keeps `main`, `foo`, and imported-call paths resolvable.
