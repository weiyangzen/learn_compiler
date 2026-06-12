# Research: sources/llvm-project/lld/test/ELF/riscv-variant-cc.s

## Purpose
validates RISC-V variant calling convention symbol marking. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv64`, `--shared`, `-d`, `-s`, `-triple=riscv32`.
- Relocation records named in the test: `R_RISCV_JMP_SLOT`, `R_RISCV_IRELATIVE`.
- ELF sections inspected or constructed: `.dynsym`, `.symtab`, `.text`.
- Assembler-defined or checked symbol data includes: `func_global_def`, `ifunc_global_def`, `func_global_undef`, `func_global_hidden`, `ifunc_global_hidden`, `ifunc_local`, `func_local`.
- Assembler directives used as data structures: `.global`, `.variant_cc`, `.global`, `.variant_cc`, `.type`, `.global`, `.global`, `.hidden`, `.type`, `.type`, `.variant_cc`, `.variant_cc`.
- FileCheck prefixes encode expected output contracts: `CHECK1`, `CHECK2`, `CHECK3`, `CHECK4`, `CHECK4-NOT`, `CHECK5`, `CHECK5-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && split-file %s %t && cd %t
llvm-mc -filetype=obj -triple=riscv64 1.s -o 1.o
ld.lld 1.o --shared -o 1.so
llvm-readelf -d -s 1.so | FileCheck --check-prefix=CHECK1 %s
llvm-mc -filetype=obj -triple=riscv64 2.s -o 2.o
ld.lld 2.o --shared -o 2.so
llvm-readelf -d -s 2.so | FileCheck --check-prefix=CHECK2 %s
llvm-mc -filetype=obj -triple=riscv32 3.s -o 3.o
ld.lld 3.o --shared -o 3.so
llvm-readelf -d -s 3.so | FileCheck --check-prefix=CHECK3 %s
```
Additional `RUN:` lines not repeated here: 6.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`, `rm`.
- target triples/features visible in commands: `riscv64`, `riscv32`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv64`, `riscv32`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`, `rm`
- Lit command count: `16`.
- Check prefixes/signals: `CHECK1`, `CHECK2`, `CHECK3`, `CHECK4`, `CHECK4-NOT`, `CHECK5`, `CHECK5-NEXT`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_JMP_SLOT`, `R_RISCV_IRELATIVE`.
- sections: `.dynsym`, `.symtab`, `.text`.
- symbols/labels: `func_global_def`, `ifunc_global_def`, `func_global_undef`, `func_global_hidden`, `ifunc_global_hidden`, `ifunc_local`, `func_local`.
