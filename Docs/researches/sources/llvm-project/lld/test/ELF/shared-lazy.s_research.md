# Research: sources/llvm-project/lld/test/ELF/shared-lazy.s

## Purpose
validates shared object interaction, dynamic sections, and exported symbol behavior. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=x86_64`, `-shared`, `-triple=x86_64-pc-linux`, `--dyn-syms`, `--dyn-symbols`, `--as-needed`, `-d`.
- Assembler-defined or checked symbol data includes: `x1`, `x2`.
- Assembler directives used as data structures: `.global`, `.weak`, `.globl`, `.byte`, `.size`, `.size`, `.globl`, `.globl`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NEXT`, `CHECK2`, `CHECK2-NEXT`, `CHECK3`, `CHECK3-EMPTY`, `CHECK4`, `CHECK4-EMPTY`, `NONEEDED`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- package or group inputs to exercise archive extraction and group rescanning rules.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && split-file %s %t && cd %t
llvm-mc -filetype=obj -triple=x86_64 a.s -o a.o && ld.lld a.o -shared -o a.so
llvm-mc -filetype=obj -triple=x86_64 b.s -o b.o && ld.lld b.o -shared -o b.so
llvm-ar rc a.a a.o
llvm-mc -filetype=obj -triple=x86_64-pc-linux ref.s -o ref.o
llvm-mc -filetype=obj -triple=x86_64-pc-linux ref2.s -o ref2.o
llvm-mc -filetype=obj -triple=x86_64-pc-linux weakref2.s -o weakref2.o
ld.lld a.a b.so ref.o -shared -o 1.so
llvm-readelf --dyn-syms 1.so | FileCheck %s
ld.lld a.so a.a ref.o -shared -o 1.so
```
Additional `RUN:` lines not repeated here: 15.

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-ar`, `FileCheck`, `not`, `rm`.
- target triples/features visible in commands: `x86_64`, `x86_64-pc-linux`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64`, `x86_64-pc-linux`.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-ar`, `FileCheck`, `not`, `rm`
- Lit command count: `25`.
- Check prefixes/signals: `CHECK`, `CHECK-NEXT`, `CHECK2`, `CHECK2-NEXT`, `CHECK3`, `CHECK3-EMPTY`, `CHECK4`, `CHECK4-EMPTY`, `NONEEDED`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- symbols/labels: `x1`, `x2`.
