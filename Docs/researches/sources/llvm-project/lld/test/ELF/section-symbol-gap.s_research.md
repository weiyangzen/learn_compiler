# Research: sources/llvm-project/lld/test/ELF/section-symbol-gap.s

## Purpose
validates section symbol creation and preservation. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64`, `--emit-relocs`, `-T`, `-S`, `-r`, `-s`.
- Relocation records named in the test: `R_X86_64_64`.
- ELF sections inspected or constructed: `.text`, `.bss`, `.symtab`.
- Assembler directives used as data structures: `.byte`.
- FileCheck prefixes encode expected output contracts: `EXE`, `RO`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
split-file %s %t
llvm-mc -filetype=obj -triple=x86_64 %t/asm -o %t.o
ld.lld --emit-relocs -T %t/lds %t.o -o %t.out
llvm-readelf -S -r -s %t.out | FileCheck %s --check-prefix=EXE
ld.lld -r -T %t/lds %t.o -o %t.ro
llvm-readelf -S -r -s %t.ro | FileCheck %s --check-prefix=RO
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- target triples/features visible in commands: `x86_64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`
- Lit command count: `6`.
- Check prefixes/signals: `EXE`, `RO`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_X86_64_64`.
- sections: `.text`, `.bss`, `.symtab`.
