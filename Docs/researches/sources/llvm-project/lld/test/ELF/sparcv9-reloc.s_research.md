# Research: sources/llvm-project/lld/test/ELF/sparcv9-reloc.s

## Purpose
validates SPARC V9 relocation and TLS behavior. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=sparcv9`, `--defsym=a=0x0123456789ABCDEF`, `--defsym=b=0x0123456789A`, `--defsym=c=0x01234567`, `-d`, `--no-show-raw-insn`, `--no-print-imm-hex`, `-s`.
- Relocation records named in the test: `R_SPARC_HH22`, `R_SPARC_HM10`, `R_SPARC_H44`, `R_SPARC_M44`, `R_SPARC_L44`, `R_SPARC_HI22`, `R_SPARC_LO10`, `R_SPARC_64`, `R_SPARC_32`.
- Assembler directives used as data structures: `.section`, `.section`, `.section`, `.section`, `.quad`, `.long`.
- FileCheck prefixes encode expected output contracts: `HEX`, `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=sparcv9 %s -o %t.o
ld.lld %t.o --defsym=a=0x0123456789ABCDEF --defsym=b=0x0123456789A --defsym=c=0x01234567 -o %t
llvm-objdump -d --no-show-raw-insn --no-print-imm-hex %t | FileCheck %s
llvm-objdump -s %t | FileCheck --check-prefix=HEX %s
```

## Dependencies
- lit feature requirements: `sparc`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- target triples/features visible in commands: `sparcv9`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `sparcv9`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- The main risk is changing linker output formatting or default layout in a way that invalidates the embedded `FileCheck` contract.

## Test and Build Signals
- `REQUIRES`: `sparc`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`
- Lit command count: `4`.
- Check prefixes/signals: `HEX`, `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_SPARC_HH22`, `R_SPARC_HM10`, `R_SPARC_H44`, `R_SPARC_M44`, `R_SPARC_L44`, `R_SPARC_HI22`, `R_SPARC_LO10`, `R_SPARC_64`, `R_SPARC_32`.
