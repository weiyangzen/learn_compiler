# Research: sources/llvm-project/lld/test/ELF/riscv-ifunc-nonpreemptible.s

## Purpose
validates RISC-V indirect function relocation and preemption rules. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv32`, `-mattr=+relax`, `-pie`, `--apply-dynamic-relocs`, `-r`, `-x`, `-s`, `-d`, `--no-show-raw-insn`, `-triple=riscv64`.
- Relocation records named in the test: `R_RISCV_RELATIVE`, `R_RISCV_IRELATIVE`.
- ELF sections inspected or constructed: `.rela.dyn`, `.got.plt`, `.text`.
- Assembler-defined or checked symbol data includes: `_start`, `func`, `ifunc0`, `ifunc1`, `ifunc2`, `.L0`, `.L1`, `.L2`, `.L3`.
- Assembler directives used as data structures: `.globl`, `.globl`, `.globl`, `.type`, `.type`, `.type`.
- FileCheck prefixes encode expected output contracts: `RELOC32`, `NO-APPLY-RELOC32`, `APPLY-RELOC32`, `SYM32`, `DIS32`, `RELOC64`, `NO-APPLY-RELOC64`, `APPLY-RELOC64`, `SYM64`, `DIS64`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=riscv32 %s -mattr=+relax -o %t.32.o
ld.lld -pie %{layout} %t.32.o -o %t.32
ld.lld -pie %{layout} %t.32.o -o %t.32-apply --apply-dynamic-relocs
llvm-readobj -r -x .got.plt %t.32 | FileCheck --check-prefixes=RELOC32,NO-APPLY-RELOC32 %s
llvm-readobj -r -x .got.plt %t.32-apply | FileCheck --check-prefixes=RELOC32,APPLY-RELOC32 %s
llvm-readelf -s %t.32 | FileCheck --check-prefix=SYM32 %s
llvm-objdump -d --no-show-raw-insn %t.32 | FileCheck --check-prefix=DIS32 %s
llvm-mc -filetype=obj -triple=riscv64 %s -mattr=+relax -o %t.64.o
ld.lld -pie %{layout} %t.64.o -o %t.64
ld.lld -pie %{layout} %t.64.o -o %t.64-apply --apply-dynamic-relocs
```
Additional `RUN:` lines not repeated here: 4.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `llvm-readelf`, `FileCheck`.
- target triples/features visible in commands: `riscv32`, `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv32`, `riscv64`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `llvm-readelf`, `FileCheck`
- Lit command count: `14`.
- Check prefixes/signals: `RELOC32`, `NO-APPLY-RELOC32`, `APPLY-RELOC32`, `SYM32`, `DIS32`, `RELOC64`, `NO-APPLY-RELOC64`, `APPLY-RELOC64`, `SYM64`, `DIS64`, `RELOC32-NEXT`, `RELOC32-LABEL`, `RELOC64-NEXT`, `RELOC64-LABEL`
- Uses disassembly bytes/instructions as a correctness signal.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_RELATIVE`, `R_RISCV_IRELATIVE`.
- sections: `.rela.dyn`, `.got.plt`, `.text`.
- symbols/labels: `_start`, `func`, `ifunc0`, `ifunc1`, `ifunc2`, `.L0`, `.L1`, `.L2`, `.L3`.
