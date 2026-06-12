# Research: sources/llvm-project/lld/test/ELF/riscv-reloc-add.s

## Purpose
validates ELF relocation handling, especially R_RISCV_ADD, R_RISCV_SUB, R_RISCV_ADD64. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv32`, `-mattr=+relax`, `-pie`, `-x`, `-triple=riscv64`, `-shared`.
- Relocation records named in the test: `R_RISCV_ADD`, `R_RISCV_SUB`, `R_RISCV_ADD64`, `R_RISCV_SUB64`.
- ELF sections inspected or constructed: `.rodata`, `.text`.
- Assembler-defined or checked symbol data includes: `_start`, `.L0`, `.L1`.
- Assembler directives used as data structures: `.section`, `.globl`, `.section`, `.word`, `.byte`, `.section`, `.quad`.
- FileCheck prefixes encode expected output contracts: `HEX`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=riscv32 -mattr=+relax %s -o %t.32.o
ld.lld -pie %t.32.o -o %t.32
llvm-readelf -x .rodata -x .debug_info %t.32 | FileCheck --check-prefix=HEX %s
llvm-mc -filetype=obj -triple=riscv64 -mattr=+relax %s -o %t.64.o
ld.lld -shared %t.64.o -o %t.64
llvm-readelf -x .rodata -x .debug_info %t.64 | FileCheck --check-prefix=HEX %s
```

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`.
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
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`
- Lit command count: `6`.
- Check prefixes/signals: `HEX`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_ADD`, `R_RISCV_SUB`, `R_RISCV_ADD64`, `R_RISCV_SUB64`.
- sections: `.rodata`, `.text`.
- symbols/labels: `_start`, `.L0`, `.L1`.
