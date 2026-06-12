# Research: sources/llvm-project/lld/test/ELF/lto/cpu-string.ll

## Purpose
Exercises ld.lld integration with LLVM LTO by assembling IR inputs, invoking LTO code generation through the linker, and checking linked output or diagnostics.

## Important APIs/data structures
- Lit/tool APIs used: `ld.lld`, `llvm-objdump`, `llvm-as`, `opt`, `FileCheck`.
- Section constructs include `.text" --no-leading-addr --no-show-raw-insn %t.so | FileCheck %s`, `.text" --no-leading-addr --no-show-raw-insn %t.znver1.so | FileCheck --check-prefix=ZNVER1 %s`.

## Control flow
- The lit flow begins with `llvm-as %s -o %t.o; ld.lld %t.o -o %t.so -shared; llvm-objdump -d --section=".text" --no-leading-addr --no-show-raw-insn %t.so | FileCheck %s`. The file contains 7 `RUN:` directives, so later phases add alternate link modes, archives, diagnostics, or disassembly checks.
- Validation is expressed through FileCheck prefixes and tool output such as symbol tables, section headers, relocations, disassembly, or expected stderr diagnostics.

## Dependencies
- Feature requirements: `x86`.
- Depends on LLVM test tools: `llvm-as`, `ld.lld`, `llvm-objdump`, `FileCheck`, `opt`.

## Integration points
- Integrates with the LTO plugin path in LLD: symbol resolution, IR merging, internalization, ThinLTO/cache handling, and target-specific codegen where applicable.
- The FileCheck prefixes in this file are the contract that future linker or backend changes must preserve or intentionally update.

## Risks
- LTO tests can be sensitive to LLVM IR optimizer behavior, target data layouts, symbol internalization, and archive/lazy-loading resolution order.

## Test/build signals
- Build/test signal is the lit `RUN:` pipeline with 7 directive(s).
- Expected-output signal uses FileCheck prefixes: `CHECK`.
- Disassembly checks verify exact machine-code relaxation or relocation results.
