# Research: sources/llvm-project/lld/test/ELF/riscv-attributes-place.s

## Purpose
validates RISC-V attribute section propagation, validation, and placement. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=riscv64`, `-e`, `-S`.
- ELF sections inspected or constructed: `.riscv.attributes`.
- Assembler-defined or checked symbol data includes: `.Lbegin`, `.Lend`.
- Assembler directives used as data structures: `.section`, `.byte`, `.section`, `.byte`, `.long`, `.asciz`, `.byte`, `.long`, `.byte`, `.asciz`, `.section`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=riscv64 %s -o %t.o
ld.lld -e 0 %t.o %t.o -o %t
llvm-readelf -S %t | FileCheck %s
```

## Dependencies
- lit feature requirements: `riscv`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- target triples/features visible in commands: `riscv64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `riscv64`.

## Risks
- RISC-V relocation semantics are sensitive to exact addends, relaxation eligibility, compressed instruction width, and rv32 versus rv64 overflow behavior.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `riscv`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`
- Lit command count: `3`.
- Check prefixes/signals: `CHECK`, `CHECK-NEXT`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- sections: `.riscv.attributes`.
- symbols/labels: `.Lbegin`, `.Lend`.
