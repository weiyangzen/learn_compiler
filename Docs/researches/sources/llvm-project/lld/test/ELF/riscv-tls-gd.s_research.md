# Research: sources/llvm-project/lld/test/ELF/riscv-tls-gd.s

## Purpose
validates TLS general-dynamic model relocation sequences. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv32`, `-shared`, `-soname=t1.so`, `-r`, `-d`, `--no-show-raw-insn`, `-x`, `-pie`, `-triple=riscv64`.
- Relocation records named in the test: `R_RISCV_TLS_DTPMOD32`, `R_RISCV_TLS_DTPREL32`, `R_RISCV_TLS_DTPMOD64`, `R_RISCV_TLS_DTPREL64`.
- ELF sections inspected or constructed: `.tbss`, `.got`, `.rela.dyn`.
- Assembler-defined or checked symbol data includes: `a`.
- Assembler directives used as data structures: `.section`, `.globl`, `.zero`, `.zero`.
- FileCheck prefixes encode expected output contracts: `GD32-REL`, `GD32`, `NOREL`, `LE32-GOT`, `IE32-REL`, `IE32-GOT`, `GD64-REL`, `GD64`, `LE64-GOT`, `IE64-REL`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
echo '.tbss; .globl b, c; b: .zero 4; c:' > %t.s
echo '.globl __tls_get_addr; __tls_get_addr:' > %tga.s
llvm-mc -filetype=obj -triple=riscv32 %s -o %t.32.o
llvm-mc -filetype=obj -triple=riscv32 %t.s -o %t1.32.o
ld.lld -shared -soname=t1.so %t1.32.o -o %t1.32.so
llvm-mc -filetype=obj -triple=riscv32 %tga.s -o %tga.32.o
ld.lld -shared %t.32.o %t1.32.o -o %t.32.so
llvm-readobj -r %t.32.so | FileCheck --check-prefix=GD32-REL %s
llvm-objdump -d --no-show-raw-insn %t.32.so | FileCheck --check-prefix=GD32 %s
ld.lld %t.32.o %t1.32.o %tga.32.o -o %t.32
```
Additional `RUN:` lines not repeated here: 24.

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
- TLS model tests can regress silently if relaxation changes preserve symbols but alter dynamic relocations, GOT entries, or descriptor call sequences.
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `llvm-readelf`, `FileCheck`, `not`, `echo`
- Lit command count: `34`.
- Check prefixes/signals: `GD32-REL`, `GD32`, `NOREL`, `LE32-GOT`, `IE32-REL`, `IE32-GOT`, `GD64-REL`, `GD64`, `LE64-GOT`, `IE64-REL`, `IE64-GOT`
- Uses disassembly bytes/instructions as a correctness signal.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_TLS_DTPMOD32`, `R_RISCV_TLS_DTPREL32`, `R_RISCV_TLS_DTPMOD64`, `R_RISCV_TLS_DTPREL64`.
- sections: `.tbss`, `.got`, `.rela.dyn`.
- symbols/labels: `a`.
