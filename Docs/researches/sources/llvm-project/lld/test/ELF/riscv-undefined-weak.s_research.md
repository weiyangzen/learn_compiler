# Research: sources/llvm-project/lld/test/ELF/riscv-undefined-weak.s

## Purpose
validates relocation treatment of undefined weak symbols. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv64`, `-shared`, `-soname=t2`, `-r`, `-e`, `-d`, `--no-show-raw-insn`, `-x`.
- Relocation records named in the test: `R_RISCV_HI20`, `R_RISCV_LO12_I`, `R_RISCV_PCREL_HI20`, `R_RISCV_PCREL_LO12_I`, `R_RISCV_PCREL_LO12_S`, `R_RISCV_CALL_PLT`, `R_RISCV_JAL`, `R_RISCV_BRANCH`, `R_RISCV_64`, `R_RISCV_32`, `R_RISCV_PLT32`.
- ELF sections inspected or constructed: `.data`, `.dynsym`, `.plt`.
- Assembler-defined or checked symbol data includes: `target`, `absolute`, `relative`, `branch`.
- Assembler directives used as data structures: `.option`, `.weak`, `.global`, `.p2align`, `.quad`, `.long`, `.word`.
- FileCheck prefixes encode expected output contracts: `RELOC`, `CHECK`, `PC`, `HEX`, `HEX-WITHOUT-PLT`, `PLT`, `HEX-WITH-PLT`, `RELOC-NEXT`, `CHECK-LABEL`, `CHECK-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=riscv64 /dev/null -o %t2.o
ld.lld -shared -soname=t2 %t2.o -o %t2.so
llvm-mc -filetype=obj -triple=riscv64 %s -o %t.o
llvm-readobj -r %t.o | FileCheck --check-prefix=RELOC %s
ld.lld -e absolute %t.o -o %t
llvm-objdump -d --no-show-raw-insn %t | FileCheck --check-prefixes=CHECK,PC %s
llvm-readelf -x .data %t | FileCheck --check-prefixes=HEX,HEX-WITHOUT-PLT %s
ld.lld -e absolute %t.o -o %t %t2.so
llvm-objdump -d --no-show-raw-insn %t | FileCheck --check-prefixes=CHECK,PLT %s
llvm-readelf -x .data %t | FileCheck --check-prefixes=HEX,HEX-WITH-PLT %s
```

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `llvm-readelf`, `FileCheck`, `not`.
- target triples/features visible in commands: `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv64`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `llvm-readelf`, `FileCheck`, `not`
- Lit command count: `10`.
- Check prefixes/signals: `RELOC`, `CHECK`, `PC`, `HEX`, `HEX-WITHOUT-PLT`, `PLT`, `HEX-WITH-PLT`, `RELOC-NEXT`, `CHECK-LABEL`, `CHECK-NEXT`
- Uses disassembly bytes/instructions as a correctness signal.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_HI20`, `R_RISCV_LO12_I`, `R_RISCV_PCREL_HI20`, `R_RISCV_PCREL_LO12_I`, `R_RISCV_PCREL_LO12_S`, `R_RISCV_CALL_PLT`, `R_RISCV_JAL`, `R_RISCV_BRANCH`, `R_RISCV_64`, `R_RISCV_32`.
- sections: `.data`, `.dynsym`, `.plt`.
- symbols/labels: `target`, `absolute`, `relative`, `branch`.
