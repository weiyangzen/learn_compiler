# Research: sources/llvm-project/lld/test/ELF/startstop-visibility.s

## Purpose
validates synthesized __start/__stop symbols for sections. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64`, `-s`, `-z`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.quad`, `.quad`, `.section`, `.global`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-DEFAULT`, `CHECK-INTERNAL`, `CHECK-HIDDEN`, `CHECK-PROTECTED`, `CHECK-ERROR`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o
ld.lld %t.o -o %t
llvm-readelf -s %t | FileCheck %s
ld.lld -z start-stop-visibility=default %t.o -o %t1
llvm-readelf -s %t1 | FileCheck --check-prefix=CHECK-DEFAULT %s
ld.lld -z start-stop-visibility=internal %t.o -o %t2
llvm-readelf -s %t2 | FileCheck --check-prefix=CHECK-INTERNAL %s
ld.lld -z start-stop-visibility=hidden %t.o -o %t3
llvm-readelf -s %t3 | FileCheck --check-prefix=CHECK-HIDDEN %s
ld.lld -z start-stop-visibility=protected %t.o -o %t4
```
Additional `RUN:` lines not repeated here: 2.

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
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`
- Lit command count: `12`.
- Check prefixes/signals: `CHECK`, `CHECK-DEFAULT`, `CHECK-INTERNAL`, `CHECK-HIDDEN`, `CHECK-PROTECTED`, `CHECK-ERROR`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- sections: `.text`.
- symbols/labels: `_start`.
