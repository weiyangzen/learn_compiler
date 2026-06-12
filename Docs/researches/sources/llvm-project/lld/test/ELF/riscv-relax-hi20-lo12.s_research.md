# Research: sources/llvm-project/lld/test/ELF/riscv-relax-hi20-lo12.s

## Purpose
validates RISC-V HI20/LO12 relocation pairing and relaxation. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv32-unknown-elf`, `-mattr=+relax`, `-triple=riscv64-unknown-elf`, `--relax-gp`, `--undefined=__global_pointer$`, `--defsym`, `-td`, `-M`, `--no-show-raw-insn`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `_start`, `undefined_weak`, `a`, `foo`, `bar`, `norelax`.
- Assembler directives used as data structures: `.global`, `.section`, `.word`, `.space`, `.byte`, `.weak`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NOT`, `CHECK-NEXT`, `CHECK-EMPTY`.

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
ld.lld --relax-gp --undefined=__global_pointer$ --defsym baz=420 rv32.o lds -o rv32
ld.lld --relax-gp --undefined=__global_pointer$ --defsym baz=420 rv64.o lds -o rv64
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

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Relaxation changes may update instruction bytes while forgetting to update relocation offsets, symbol values, alignment padding, or emitted relocations.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `rm`
- Lit command count: `7`.
- Check prefixes/signals: `CHECK`, `CHECK-NOT`, `CHECK-NEXT`, `CHECK-EMPTY`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- sections: `.text`.
- symbols/labels: `_start`, `undefined_weak`, `a`, `foo`, `bar`, `norelax`.
