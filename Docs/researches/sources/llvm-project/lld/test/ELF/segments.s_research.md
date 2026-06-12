# Research: sources/llvm-project/lld/test/ELF/segments.s

## Purpose
validates ELF program header and segment layout. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-filetype=obj`, `-triple=x86_64`, `-l`, `--no-rosegment`, `--rosegment`, `--omagic`, `--no-omagic`, `-T`, `-N`, `-n`, `--nmagic`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.global`, `.section`, `.section`, `.section`, `.section`, `.section`, `.section`, `.section`.
- FileCheck prefixes encode expected output contracts: `ROSEGMENT`, `ROSEGMENT1`, `NOROSEGMENT`, `NOROSEGMENT1`, `OMAGIC`, `NMAGIC`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
rm -rf %t && split-file %s %t && cd %t
llvm-mc -filetype=obj -triple=x86_64 a.s -o a.o
ld.lld a.o -o a
llvm-readelf -l a | FileCheck --check-prefix=ROSEGMENT %s
ld.lld --no-rosegment --rosegment a.o -o - | cmp - a
ld.lld --omagic --no-omagic a.o -o - | cmp - a
ld.lld --rosegment a.o -T a.lds -o ro1
llvm-readelf -l ro1 | FileCheck --check-prefix=ROSEGMENT1 %s
ld.lld --no-rosegment a.o -o noro
llvm-readelf -l noro | FileCheck --check-prefix=NOROSEGMENT %s
```
Additional `RUN:` lines not repeated here: 8.

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `cmp`, `rm`.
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
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `cmp`, `rm`
- Lit command count: `18`.
- Check prefixes/signals: `ROSEGMENT`, `ROSEGMENT1`, `NOROSEGMENT`, `NOROSEGMENT1`, `OMAGIC`, `NMAGIC`
- Uses byte-for-byte comparison as a correctness signal.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- sections: `.text`.
- symbols/labels: `_start`.
