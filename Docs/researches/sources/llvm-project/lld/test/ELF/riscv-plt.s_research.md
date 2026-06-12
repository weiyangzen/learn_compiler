# Research: sources/llvm-project/lld/test/ELF/riscv-plt.s

## Purpose
validates Procedure Linkage Table and GOT/PLT generation. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv32`, `-shared`, `-soname=t1.32.so`, `-z`, `-S`, `-s`, `-r`, `-x`, `-d`, `--no-show-raw-insn`, `-triple=riscv64` and 1 more.
- Relocation records named in the test: `R_RISCV_JUMP_SLOT`.
- ELF sections inspected or constructed: `.got.plt`, `.plt`, `.rela.plt`.
- Assembler-defined or checked symbol data includes: `_start`, `foo`, `bar`, `weak`.
- Assembler directives used as data structures: `.global`, `.weak`.
- FileCheck prefixes encode expected output contracts: `SEC`, `NM`, `RELOC32`, `GOTPLT32`, `DIS`, `DIS32`, `RELOC64`, `GOTPLT64`, `DIS64`, `RELOC32-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
echo '.globl bar, weak; .type bar,@function; .type weak,@function; bar: weak:' > %t1.s
llvm-mc -filetype=obj -triple=riscv32 %t1.s -o %t1.32.o
ld.lld -shared %t1.32.o -soname=t1.32.so -o %t1.32.so
llvm-mc -filetype=obj -triple=riscv32 %s -o %t.32.o
ld.lld %t.32.o %t1.32.so -z separate-code -o %t.32
llvm-readelf -S -s %t.32 | FileCheck --check-prefixes=SEC,NM %s
llvm-readobj -r %t.32 | FileCheck --check-prefix=RELOC32 %s
llvm-readelf -x .got.plt %t.32 | FileCheck --check-prefix=GOTPLT32 %s
llvm-objdump -d --no-show-raw-insn %t.32 | FileCheck --check-prefixes=DIS,DIS32 %s
llvm-mc -filetype=obj -triple=riscv64 %t1.s -o %t1.64.o
```
Additional `RUN:` lines not repeated here: 7.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `llvm-readelf`, `FileCheck`, `not`, `echo`.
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
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `llvm-readelf`, `FileCheck`, `not`, `echo`
- Lit command count: `17`.
- Check prefixes/signals: `SEC`, `NM`, `RELOC32`, `GOTPLT32`, `DIS`, `DIS32`, `RELOC64`, `GOTPLT64`, `DIS64`, `RELOC32-NEXT`, `RELOC64-NEXT`
- Uses disassembly bytes/instructions as a correctness signal.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_JUMP_SLOT`.
- sections: `.got.plt`, `.plt`, `.rela.plt`.
- symbols/labels: `_start`, `foo`, `bar`, `weak`.
