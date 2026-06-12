# Research: sources/llvm-project/lld/test/ELF/x86-64-reloc-gotpc64.s

## Purpose
This lit regression test covers x86-64 relocation, relaxation, and diagnostic behavior for `x86-64-reloc-gotpc64.s`. Source comments identify the scenario: SECTION: .got.plt PROGBITS 00000000000032f0 0002f0 000018 0x3300 (.got.plt) - 0x1274 = 8316. The checked contract is driven by options such as `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `-readelf`, `-check-prefix=SECTION`.

## Important APIs/Data Structures
- assembler/source directives: `.global`.
- linker and tool options: `-mc`, `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `-readelf`, `-check-prefix=SECTION`, `-objdump`, `--no-print-imm-hex`.
- symbols, labels, or IR functions under test: `gotpc64`.

## Control Flow
- Lit drives the test through: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o; ld.lld %t.o -shared -o %t.so; llvm-readelf -S %t.so | FileCheck %s -check-prefix=SECTION; llvm-objdump --no-print-imm-hex -d %t.so | FileCheck %s`.
- Assembly or IR execution shape is represented by labels/functions: `gotpc64`.
- FileCheck expectation groups include `SECTION`, `CHECK`, `CHECK-NEXT`.

## Dependencies
- required lit features: `x86`.
- target triples used: `x86_64-pc-linux`.
- tool dependencies: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, `FileCheck`.

## Integration Points
- x86-64 target code in lld/ELF, including relocation range checking, GOTPC/GOTOFF relaxation, PLT layout, feature notes, and dynamic relocation diagnostics.

## Risks
- Relocation range checks and addend calculations are easy to regress because checked bytes or diagnostics encode exact architecture semantics.

## Test/Build Signals
- RUN lines: 4; FileCheck/expectation lines mentioning CHECK: 2.
- Negative-link coverage: no; disassembly inspection: yes; ELF/symbol metadata inspection: yes.
- Shared-library link coverage: yes; relocatable-link coverage: no.
- The report is based only on this source file and its embedded lit/FileCheck specification.
