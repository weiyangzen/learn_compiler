# Research: sources/llvm-project/lld/test/ELF/riscv-vendor-relocations.s

## Purpose
validates handling of vendor RISC-V relocations. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-triple`, `-filetype=obj`, `-pie`.
- Relocation records named in the test: `R_RISCV_VENDOR`, `R_RISCV_CUSTOM255`, `R_RISCV_32`, `R_RISCV_CUSTOM192`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `TARGET`, `INVALID_VENDOR`.
- Assembler directives used as data structures: `.option`, `.global`, `.reloc`, `.reloc`, `.section`, `.reloc`, `.reloc`, `.section`, `.section`, `.reloc`, `.section`, `.reloc`.
- FileCheck prefixes encode expected output contracts: `CHECK`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -triple riscv32 %s -filetype=obj -o %t.o
not ld.lld -pie %t.o -o /dev/null 2>&1 | FileCheck %s
```

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- target triples/features visible in commands: `riscv32`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- covers target triples: `riscv32`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `FileCheck`, `not`
- Lit command count: `2`.
- Check prefixes/signals: `CHECK`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.

Key tokens watched by the test include:
- relocations: `R_RISCV_VENDOR`, `R_RISCV_CUSTOM255`, `R_RISCV_32`, `R_RISCV_CUSTOM192`.
- sections: `.text`.
- symbols/labels: `TARGET`, `INVALID_VENDOR`.
