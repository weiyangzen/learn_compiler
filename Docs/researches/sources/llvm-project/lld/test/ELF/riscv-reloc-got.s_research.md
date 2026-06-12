# Research: sources/llvm-project/lld/test/ELF/riscv-reloc-got.s

## Purpose
validates GOT relocation generation and relaxation. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv32`, `-shared`, `-soname=t1.so`, `-position-independent`, `-S`, `-r`, `-x`, `-d`, `--no-show-raw-insn`, `-triple=riscv64`.
- Relocation records named in the test: `R_RISCV_32`, `R_RISCV_64`.
- ELF sections inspected or constructed: `.got`, `.rela.dyn`, `.data`.
- Assembler-defined or checked symbol data includes: `a`.
- Assembler directives used as data structures: `.long`.
- FileCheck prefixes encode expected output contracts: `SEC32`, `RELOC32`, `NM32`, `HEX32`, `DIS32`, `SEC64`, `RELOC64`, `NM64`, `HEX64`, `DIS64`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
echo '.globl b; b:' | llvm-mc -filetype=obj -triple=riscv32 - -o %t1.o
ld.lld -shared %t1.o -soname=t1.so -o %t1.so
llvm-mc -filetype=obj -triple=riscv32 -position-independent %s -o %t.o
ld.lld %t.o %t1.so -o %t
llvm-readelf -S %t | FileCheck --check-prefix=SEC32 %s
llvm-readobj -r %t | FileCheck --check-prefix=RELOC32 %s
llvm-nm %t | FileCheck --check-prefix=NM32 %s
llvm-readobj -x .got %t | FileCheck --check-prefix=HEX32 %s
llvm-objdump -d --no-show-raw-insn %t | FileCheck --check-prefix=DIS32 %s
echo '.globl b; b:' | llvm-mc -filetype=obj -triple=riscv64 - -o %t1.o
```
Additional `RUN:` lines not repeated here: 8.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `llvm-readelf`, `llvm-nm`, `FileCheck`, `echo`.
- target triples/features visible in commands: `riscv32`, `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv32`, `riscv64`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `llvm-readelf`, `llvm-nm`, `FileCheck`, `echo`
- Lit command count: `18`.
- Check prefixes/signals: `SEC32`, `RELOC32`, `NM32`, `HEX32`, `DIS32`, `SEC64`, `RELOC64`, `NM64`, `HEX64`, `DIS64`, `RELOC32-NEXT`, `RELOC64-NEXT`
- Uses disassembly bytes/instructions as a correctness signal.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_32`, `R_RISCV_64`.
- sections: `.got`, `.rela.dyn`, `.data`.
- symbols/labels: `a`.
