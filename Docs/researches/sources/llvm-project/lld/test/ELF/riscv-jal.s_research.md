# Research: sources/llvm-project/lld/test/ELF/riscv-jal.s

## Purpose
validates RISC-V JAL relocation encoding and range checking. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=riscv32`, `-mattr=-relax`, `-triple=riscv64`, `--defsym`, `-d`.
- Relocation records named in the test: `R_RISCV_JAL`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.global`.
- FileCheck prefixes encode expected output contracts: `CHECK-32`, `CHECK-64`, `LIMITS-32`, `LIMITS-64`, `ERROR-RANGE`, `ERROR-ALIGN`.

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
ld.lld 32.o --defsym foo=_start+4 --defsym bar=_start -o out.32
ld.lld 64.o --defsym foo=_start+4 --defsym bar=_start -o out.64
llvm-objdump -d out.32 | FileCheck %s --check-prefix=CHECK-32
llvm-objdump -d out.64 | FileCheck %s --check-prefix=CHECK-64
ld.lld 32.o --defsym foo=_start+0xffffe --defsym bar=_start+4-0x100000 -o out.32.limits
ld.lld 64.o --defsym foo=_start+0xffffe --defsym bar=_start+4-0x100000 -o out.64.limits
llvm-objdump -d out.32.limits | FileCheck --check-prefix=LIMITS-32 %s
```
Additional `RUN:` lines not repeated here: 5.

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
- Lit command count: `15`.
- Check prefixes/signals: `CHECK-32`, `CHECK-64`, `LIMITS-32`, `LIMITS-64`, `ERROR-RANGE`, `ERROR-ALIGN`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_RISCV_JAL`.
- sections: `.text`.
- symbols/labels: `_start`.
