# Research: sources/llvm-project/lld/test/ELF/riscv-tls-ie.s

## Purpose
validates TLS initial-exec model relocation sequences. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv32`, `-shared`, `-r`, `-d`, `--no-show-raw-insn`, `-x`, `-triple=riscv64`.
- Relocation records named in the test: `R_RISCV_TLS_TPREL32`, `R_RISCV_TLS_TPREL64`.
- ELF sections inspected or constructed: `.got`, `.rela.dyn`, `.tbss`.
- Assembler-defined or checked symbol data includes: `a`, `b`.
- Assembler directives used as data structures: `.section`, `.globl`, `.zero`, `.zero`.
- FileCheck prefixes encode expected output contracts: `IE32-REL`, `IE`, `IE32`, `NOREL`, `LE32-GOT`, `LE`, `LE32`, `IE64-REL`, `IE64`, `LE64-GOT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=riscv32 %s -o %t.32.o
ld.lld -shared %t.32.o -o %t.32.so
llvm-readobj -r -d %t.32.so | FileCheck --check-prefix=IE32-REL %s
llvm-objdump -d --no-show-raw-insn %t.32.so | FileCheck --check-prefixes=IE,IE32 %s
ld.lld %t.32.o -o %t.32
llvm-readelf -r %t.32 | FileCheck --check-prefix=NOREL %s
llvm-readelf -x .got %t.32 | FileCheck --check-prefix=LE32-GOT %s
llvm-objdump -d --no-show-raw-insn %t.32 | FileCheck --check-prefixes=LE,LE32 %s
llvm-mc -filetype=obj -triple=riscv64 %s -o %t.64.o
ld.lld -shared %t.64.o -o %t.64.so
```
Additional `RUN:` lines not repeated here: 6.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `llvm-readelf`, `FileCheck`.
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
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `llvm-readelf`, `FileCheck`
- Lit command count: `16`.
- Check prefixes/signals: `IE32-REL`, `IE`, `IE32`, `NOREL`, `LE32-GOT`, `LE`, `LE32`, `IE64-REL`, `IE64`, `LE64-GOT`, `LE64`
- Uses disassembly bytes/instructions as a correctness signal.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_TLS_TPREL32`, `R_RISCV_TLS_TPREL64`.
- sections: `.got`, `.rela.dyn`, `.tbss`.
- symbols/labels: `a`, `b`.
