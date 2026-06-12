# Research: sources/llvm-project/lld/test/ELF/riscv-tls-le.s

## Purpose
validates TLS local-exec model relocation sequences. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv32`, `--relax`, `-p`, `-d`, `--no-show-raw-insn`, `-pie`, `--no-relax`, `-triple=riscv64`, `-mattr=+relax`, `-shared`.
- Relocation records named in the test: `R_RISCV_RELAX`, `R_RISCV_TPREL_HI20`, `R_RISCV_TPREL_LO12_I`, `R_RISCV_TPREL_LO12_S`.
- ELF sections inspected or constructed: `.text`, `.tbss`.
- Assembler-defined or checked symbol data includes: `a`, `.LANCHOR0`.
- Assembler directives used as data structures: `.section`, `.space`, `.space`, `.globl`, `.zero`.
- FileCheck prefixes encode expected output contracts: `NM`, `LE`, `LE-RELAX`, `ERR`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=riscv32 %s -o %t.32.o
ld.lld --relax %t.32.o -o %t.32
llvm-nm -p %t.32 | FileCheck --check-prefixes=NM %s
llvm-objdump -d --no-show-raw-insn %t.32 | FileCheck --check-prefixes=LE %s
ld.lld -pie --no-relax %t.32.o -o %t.32
llvm-objdump -d --no-show-raw-insn %t.32 | FileCheck --check-prefixes=LE %s
llvm-mc -filetype=obj -triple=riscv64 -mattr=+relax %s -o %t.64.o
ld.lld --no-relax %t.64.o -o %t.64
llvm-objdump -d --no-show-raw-insn %t.64 | FileCheck --check-prefixes=LE %s
ld.lld -pie --no-relax %t.64.o -o %t.64
```
Additional `RUN:` lines not repeated here: 4.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-nm`, `FileCheck`, `not`.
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
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `llvm-nm`, `FileCheck`, `not`
- Lit command count: `14`.
- Check prefixes/signals: `NM`, `LE`, `LE-RELAX`, `ERR`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_RELAX`, `R_RISCV_TPREL_HI20`, `R_RISCV_TPREL_LO12_I`, `R_RISCV_TPREL_LO12_S`.
- sections: `.text`, `.tbss`.
- symbols/labels: `a`, `.LANCHOR0`.
