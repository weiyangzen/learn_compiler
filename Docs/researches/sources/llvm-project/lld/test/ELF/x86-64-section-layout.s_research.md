# Research: sources/llvm-project/lld/test/ELF/x86-64-section-layout.s

## Purpose
- Regression coverage for x86-64 ELF section and segment layout with linker options `--section-start=.note=0x200300`, `-T`, `-z`, `-z norelro`, `-z lrodata-after-bss`, `-z nolrodata-after-bss`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `split-file`, `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- Linker options under test include: `--section-start=.note=0x200300`, `-T`, `-z`, `-z norelro`, `-z lrodata-after-bss`, `-z nolrodata-after-bss`, `--fatal-warnings`, `-z keep-text-section-prefix`.
- Source-level symbols/directives include: `.globl _start, _etext, _edata, _end`, `_start`, `.globl f`, `f`, `.globl f1`, `f1`, `.globl g`, `g`, `.globl h`, `h`.
- Section or segment structures referenced include: `.section .note,"a",@note; .space 1`, `.section .rodata,"a",@progbits; .space 1`, `.section .data,"aw",@progbits; .space 1`, `.section .bss,"aw",@nobits; .space 0x1800`, `.section .tdata,"awT",@progbits; .space 1`, `.section .tbss,"awT",@nobits; .space 1`, `.section .tbss.1,"awT",@nobits; .space 1`, `.section .lrodata,"al"; .space 1`.
- FileCheck assertion families include: `CHECK`, `CHECK1`, `CHECK2`, `CHECK3`, `CHECK4`, `CHECK5`, `CHECK-NEXT`, `CHECK1-NEXT`, `CHECK2-NEXT`, `CHECK3-NEXT`, `CHECK4-NEXT`, `CHECK5-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t && split-file %s %t && cd %t` | `llvm-mc -filetype=obj -triple=x86_64 --defsym=BSS=1 a.s -o a.o` | `ld.lld --section-start=.note=0x200300 a.o -o a` | `llvm-readelf -S -l -sX a | FileCheck %s` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld ELF test harness, x86/x86-64 assembly support where gated, and LLVM object inspection tools available through lit substitutions.

## Integration Points
- Integrates with lld/ELF code paths for relocation scanning, synthetic section construction, dynamic relocation emission, PLT/GOT layout, TLS relaxation, linker scripts, or `-z` option policy according to the scenario.
- The checks connect assembler-level relocations and symbols to externally visible ELF sections, headers, diagnostics, and disassembly.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `CHECK1`, `CHECK2`, `CHECK3`, `CHECK4`, `CHECK5`, `CHECK-NEXT`, `CHECK1-NEXT`, `CHECK2-NEXT`, `CHECK3-NEXT`.
