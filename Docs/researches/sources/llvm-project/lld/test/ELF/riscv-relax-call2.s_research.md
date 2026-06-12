# Research: sources/llvm-project/lld/test/ELF/riscv-relax-call2.s

## Purpose
validates RISC-V call and call relaxation relocation handling. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv64`, `-mattr=+c,+relax`, `-T`, `-d`, `--no-show-raw-insn`, `-M`, `-pie`, `-z`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `_start`, `ifunc`.
- Assembler directives used as data structures: `.global`, `.section`, `.balign`, `.type`.
- FileCheck prefixes encode expected output contracts: `CHECK2`, `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECK2-LABEL`, `CHECK2-NEXT`, `CHECK2-EMPTY`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && split-file %s %t && cd %t
llvm-mc -filetype=obj -triple=riscv64 -mattr=+c,+relax a.s -o a.o
ld.lld -T lds a.o -o a
llvm-objdump -d --no-show-raw-insn -M no-aliases a | FileCheck %s
ld.lld -T lds -pie a.o -o a.pie
llvm-objdump -d --no-show-raw-insn -M no-aliases a.pie | FileCheck %s
ld.lld -T lds -pie -z notext -z ifunc-noplt a.o -o a.ifunc-noplt
llvm-objdump -d --no-show-raw-insn -M no-aliases a.ifunc-noplt | FileCheck %s --check-prefix=CHECK2
```

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`.
- target triples/features visible in commands: `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv64`.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Relaxation changes may update instruction bytes while forgetting to update relocation offsets, symbol values, alignment padding, or emitted relocations.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`
- Lit command count: `8`.
- Check prefixes/signals: `CHECK2`, `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-EMPTY`, `CHECK2-LABEL`, `CHECK2-NEXT`, `CHECK2-EMPTY`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- sections: `.text`.
- symbols/labels: `_start`, `ifunc`.
