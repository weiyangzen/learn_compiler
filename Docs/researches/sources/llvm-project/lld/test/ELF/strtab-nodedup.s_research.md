# Research: sources/llvm-project/lld/test/ELF/strtab-nodedup.s

## Purpose
validates non-deduplicated string table behavior. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64`, `-p`, `-r`, `-O2`, `-s`.
- ELF sections inspected or constructed: `.symtab`, `.strtab`, `.text`.
- Assembler-defined or checked symbol data includes: `foo`, `local`.
- Assembler directives used as data structures: `.global`, `.weak`.
- FileCheck prefixes encode expected output contracts: `NODEDUP`, `SYMTAB`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
split-file %s %t
llvm-mc -filetype=obj -triple=x86_64 %t/a.s -o %t/a.o
llvm-mc -filetype=obj -triple=x86_64 %t/b.s -o %t/b.o
ld.lld %t/a.o %t/b.o -o %t/a
llvm-readelf -p .strtab %t/a | FileCheck %s --check-prefix=NODEDUP
ld.lld -r -O2 %t/a.o %t/b.o -o %t/a.ro
llvm-readelf -p .strtab %t/a.ro | FileCheck %s --check-prefix=NODEDUP
llvm-readelf -s %t/a.ro | FileCheck %s --check-prefix=SYMTAB
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`.
- target triples/features visible in commands: `x86_64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64`.

## Risks
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`
- Lit command count: `8`.
- Check prefixes/signals: `NODEDUP`, `SYMTAB`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- sections: `.symtab`, `.strtab`, `.text`.
- symbols/labels: `foo`, `local`.
