# Research: sources/llvm-project/lld/test/ELF/systemz-gotent-relax-align.s

## Purpose
validates RISC-V linker relaxation around alignment padding. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=s390x-unknown-linux`, `-S`, `-r`, `-x`, `--no-print-imm-hex`, `-d`.
- Relocation records named in the test: `R_390_GOTENT`.
- ELF sections inspected or constructed: `.got`, `.got.plt`, `.data`, `.text`.
- Assembler-defined or checked symbol data includes: `var_align`, `var_unalign`, `_start`.
- Assembler directives used as data structures: `.globl`, `.hidden`, `.align`, `.long`, `.globl`, `.hidden`, `.byte`, `.globl`, `.type`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `DISASM`, `CHECK-NEXT`, `CHECK-LABEL`, `DISASM-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=s390x-unknown-linux %s -o %t.o
ld.lld %t.o -o %t1
llvm-readelf -S -r -x .got -x .got.plt %t1 | FileCheck --check-prefixes=CHECK %s
llvm-objdump --no-print-imm-hex -d %t1 | FileCheck --check-prefix=DISASM %s
```

## Dependencies
- lit feature requirements: `systemz`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-readelf`, `FileCheck`, `not`.
- target triples/features visible in commands: `s390x-unknown-linux`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `s390x-unknown-linux`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- Relaxation changes may update instruction bytes while forgetting to update relocation offsets, symbol values, alignment padding, or emitted relocations.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `systemz`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-readelf`, `FileCheck`, `not`
- Lit command count: `4`.
- Check prefixes/signals: `CHECK`, `DISASM`, `CHECK-NEXT`, `CHECK-LABEL`, `DISASM-NEXT`
- Uses disassembly bytes/instructions as a correctness signal.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_390_GOTENT`.
- sections: `.got`, `.got.plt`, `.data`, `.text`.
- symbols/labels: `var_align`, `var_unalign`, `_start`.
