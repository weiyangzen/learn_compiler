# Research: sources/llvm-project/lld/test/ELF/riscv-pcrel-hilo.s

## Purpose
validates RISC-V PC-relative HI20/LO12 pairing, diagnostics, and relaxation. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv32`, `-mattr=-relax`, `-triple=riscv64`, `--defsym`, `-d`, `--no-show-raw-insn`, `-pie`.
- Relocation records named in the test: `R_RISCV_PCREL_HI20`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `_start`, `.L1`.
- Assembler directives used as data structures: `.global`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NEXT`, `LIMITS`, `ERROR`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && mkdir %t && cd %t
llvm-mc -filetype=obj -triple=riscv32 -mattr=-relax %s -o 32.o
llvm-mc -filetype=obj -triple=riscv64 -mattr=-relax %s -o 64.o
ld.lld 32.o --defsym foo=_start+12 --defsym bar=_start -o out.32
ld.lld 64.o --defsym foo=_start+12 --defsym bar=_start -o out.64
llvm-objdump -d --no-show-raw-insn out.32 | FileCheck %s
llvm-objdump -d --no-show-raw-insn out.64 | FileCheck %s
ld.lld -pie 32.o --defsym foo=_start+12 --defsym bar=_start -o out.32
ld.lld -pie 64.o --defsym foo=_start+12 --defsym bar=_start -o out.64
llvm-objdump -d --no-show-raw-insn out.32 | FileCheck %s
```
Additional `RUN:` lines not repeated here: 7.

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`, `mkdir`.
- target triples/features visible in commands: `riscv32`, `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv32`, `riscv64`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `rm`, `mkdir`
- Lit command count: `17`.
- Check prefixes/signals: `CHECK`, `CHECK-NEXT`, `LIMITS`, `ERROR`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_PCREL_HI20`.
- sections: `.text`.
- symbols/labels: `_start`, `.L1`.
