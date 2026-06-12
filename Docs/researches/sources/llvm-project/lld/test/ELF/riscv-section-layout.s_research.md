# Research: sources/llvm-project/lld/test/ELF/riscv-section-layout.s

## Purpose
validates output section ordering, addresses, and segment membership. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv32`, `-pie`, `-S`, `-sX`, `--defsym=SDATA=1`, `-triple=riscv64`.
- ELF sections inspected or constructed: `.rodata`, `.text`, `.tdata`, `.tbss`, `.dynamic`, `.got`, `.data`, `.bss`, `.dynsym`.
- Assembler-defined or checked symbol data includes: `_etext`, `_edata`, `__bss_start`.
- Assembler directives used as data structures: `.globl`, `.section`, `.section`, `.section`, `.section`, `.section`, `.section`, `.section`, `.section`, `.section`, `.section`, `.section`.
- FileCheck prefixes encode expected output contracts: `NOSDATA`, `CHECK`, `CHECK-NEXT`, `CHECK-DAG`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=riscv32 %s -o %t.32.o
ld.lld -pie %t.32.o -o %t.32
llvm-readelf -S -sX %t.32 | FileCheck %s --check-prefix=NOSDATA
llvm-mc -filetype=obj -triple=riscv32 --defsym=SDATA=1 %s -o %t.32s.o
ld.lld -pie %t.32s.o -o %t.32s
llvm-readelf -S -sX %t.32s | FileCheck %s
llvm-mc -filetype=obj -triple=riscv64 %s -o %t.64.o
ld.lld -pie %t.64.o -o %t.64
llvm-readelf -S -sX %t.64 | FileCheck %s --check-prefix=NOSDATA
llvm-mc -filetype=obj -triple=riscv64 --defsym=SDATA=1 %s -o %t.64s.o
```
Additional `RUN:` lines not repeated here: 2.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`.
- target triples/features visible in commands: `riscv32`, `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv32`, `riscv64`.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`
- Lit command count: `12`.
- Check prefixes/signals: `NOSDATA`, `CHECK`, `CHECK-NEXT`, `CHECK-DAG`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- sections: `.rodata`, `.text`, `.tdata`, `.tbss`, `.dynamic`, `.got`, `.data`, `.bss`, `.dynsym`.
- symbols/labels: `_etext`, `_edata`, `__bss_start`.
