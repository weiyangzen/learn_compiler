# Research: sources/llvm-project/lld/test/ELF/riscv-gp.s

## Purpose
validates RISC-V global pointer and small-data relaxation behavior. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv32`, `-pie`, `-S`, `-s`, `-shared`, `-triple=riscv64`, `--no-dynamic-linker`, `--export-dynamic`, `-r`.
- Relocation records named in the test: `R_RISCV_PCREL_HI20`.
- ELF sections inspected or constructed: `.dynsym`, `.symtab`.
- Assembler directives used as data structures: `.section`.
- FileCheck prefixes encode expected output contracts: `SEC32`, `ERR`, `SEC64`, `STATICE`, `RELOCATABLE`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=riscv32 %s -o %t.32.o
ld.lld -pie %t.32.o -o %t.32
llvm-readelf -S -s %t.32 | FileCheck --check-prefix=SEC32 %s
not ld.lld -shared %t.32.o -o /dev/null 2>&1 | FileCheck --check-prefix=ERR %s
llvm-mc -filetype=obj -triple=riscv64 %s -o %t.64.o
ld.lld -pie %t.64.o -o %t.64
llvm-readelf -S -s %t.64 | FileCheck --check-prefix=SEC64 %s
not ld.lld -shared %t.64.o -o /dev/null 2>&1 | FileCheck --check-prefix=ERR %s
ld.lld -pie --no-dynamic-linker --export-dynamic %t.64.o -o %t.64e
llvm-readelf -s %t.64e | FileCheck %s --check-prefix=STATICE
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
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`
- Lit command count: `12`.
- Check prefixes/signals: `SEC32`, `ERR`, `SEC64`, `STATICE`, `RELOCATABLE`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_PCREL_HI20`.
- sections: `.dynsym`, `.symtab`.
