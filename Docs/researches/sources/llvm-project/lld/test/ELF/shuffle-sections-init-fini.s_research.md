# Research: sources/llvm-project/lld/test/ELF/shuffle-sections-init-fini.s

## Purpose
validates deterministic and randomized section shuffling behavior. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64`, `-z`, `-x`, `--shuffle-sections`, `-T`.
- ELF sections inspected or constructed: `.init_array`, `.fini_array`.
- Assembler directives used as data structures: `.section`, `.byte`, `.section`, `.section`, `.section`, `.section`, `.byte`, `.section`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `ORDERED`, `SHUFFLED`, `CHECK-NEXT`, `CHECK2`, `ORDERED2`, `SHUFFLED2`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o
ld.lld -z norelro %t.o -o %t
llvm-readelf -x .init -x .fini -x .init_array -x .fini_array %t | \
  FileCheck --check-prefixes=CHECK,ORDERED %s
ld.lld -z norelro %t.o --shuffle-sections '*=1' -o %t1
llvm-readelf -x .init -x .fini -x .init_array -x .fini_array %t1 | \
  FileCheck --check-prefixes=CHECK,SHUFFLED %s
echo 'SECTIONS { \
  .init_array : { *(.init_array*) } \
  .fini_array : { *(.fini_array*) }}' > %t.script
```
Additional `RUN:` lines not repeated here: 6.

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `echo`.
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
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `echo`
- Lit command count: `16`.
- Check prefixes/signals: `CHECK`, `ORDERED`, `SHUFFLED`, `CHECK-NEXT`, `CHECK2`, `ORDERED2`, `SHUFFLED2`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- sections: `.init_array`, `.fini_array`.
