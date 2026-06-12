# Research: sources/llvm-project/lld/test/ELF/riscv-relax-hi20-lo12-pie.s

## Purpose
validates RISC-V HI20/LO12 relocation pairing and relaxation. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv32-unknown-elf`, `-mattr=+relax`, `-triple=riscv64-unknown-elf`, `--relax-gp`, `--undefined=__global_pointer$`, `-pie`, `-shared`, `-td`, `-M`, `--no-show-raw-insn`.
- Relocation records named in the test: `R_RISCV_HI20`, `R_RISCV_LO12_I`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `abs`, `_start`.
- Assembler directives used as data structures: `.globl`, `.global`, `.reloc`, `.reloc`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && split-file %s %t && cd %t
llvm-mc -filetype=obj -triple=riscv32-unknown-elf -mattr=+relax a.s -o rv32.o
llvm-mc -filetype=obj -triple=riscv64-unknown-elf -mattr=+relax a.s -o rv64.o
llvm-mc -filetype=obj -triple=riscv64-unknown-elf -mattr=+relax a.s -o rv64-pie.o
ld.lld --relax-gp --undefined=__global_pointer$ rv32.o lds -pie -o rv32
ld.lld --relax-gp --undefined=__global_pointer$ rv64.o lds -shared -o rv64
llvm-objdump -td -M no-aliases --no-show-raw-insn rv32 | FileCheck %s
llvm-objdump -td -M no-aliases --no-show-raw-insn rv64 | FileCheck %s
```

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`.
- target triples/features visible in commands: `riscv32-unknown-elf`, `riscv64-unknown-elf`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv32-unknown-elf`, `riscv64-unknown-elf`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Relaxation changes may update instruction bytes while forgetting to update relocation offsets, symbol values, alignment padding, or emitted relocations.
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`
- Lit command count: `8`.
- Check prefixes/signals: `CHECK`, `CHECK-NEXT`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_HI20`, `R_RISCV_LO12_I`.
- sections: `.text`.
- symbols/labels: `abs`, `_start`.
