# Research: sources/llvm-project/lld/test/ELF/separate-segments.s

## Purpose
validates ELF program header and segment layout. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64`, `-pie`, `-l`, `-z`.
- ELF sections inspected or constructed: `.data`.
- Assembler directives used as data structures: `.byte`.
- FileCheck prefixes encode expected output contracts: `NONE`, `CODE`, `ALL`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o
ld.lld -pie %t.o -o %t
llvm-readelf -l %t | FileCheck --check-prefix=NONE %s
ld.lld -pie %t.o -z separate-code -o %t
llvm-readelf -l %t | FileCheck --check-prefix=CODE %s
ld.lld -pie %t.o -z separate-loadable-segments -o %t
llvm-readelf -l %t | FileCheck --check-prefix=ALL %s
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

## Risks
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`
- Lit command count: `7`.
- Check prefixes/signals: `NONE`, `CODE`, `ALL`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- sections: `.data`.
