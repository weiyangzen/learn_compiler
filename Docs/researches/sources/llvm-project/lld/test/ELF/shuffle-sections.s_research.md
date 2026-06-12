# Research: sources/llvm-project/lld/test/ELF/shuffle-sections.s

## Purpose
validates deterministic and randomized section shuffling behavior. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64`, `-x`, `--shuffle-sections='*=1'`, `--symbol-ordering-file`, `--shuffle-sections='*=2'`, `-z`, `--shuffle-sections='*=3'`, `--shuffle-sections`, `-1`, `-DV`, `--shuffle-sections=a=` and 6 more.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `_start`, `foo`, `bar`, `zed`.
- Assembler directives used as data structures: `.global`, `.byte`, `.section`, `.global`, `.byte`, `.section`, `.global`, `.byte`, `.section`, `.global`, `.byte`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NEXT`, `SHUFFLE1`, `SHUFFLE2`, `SHUFFLE3`, `SHUFFLE-1`, `SHUFFLE4`, `USAGE`, `INVALID`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o
ld.lld %t.o -o %t.out
llvm-readelf -x .text %t.out | FileCheck %s
ld.lld --shuffle-sections='*=1' %t.o -o %t1.out
llvm-readelf -x .text %t1.out | FileCheck %s --check-prefix=SHUFFLE1
echo "foo" > %t_order.txt
echo "_start " >> %t_order.txt
ld.lld --symbol-ordering-file %t_order.txt --shuffle-sections='*=2' %t.o -o %t2.out
llvm-readelf -x .text %t2.out | FileCheck %s --check-prefix=SHUFFLE2
ld.lld -z norelro --symbol-ordering-file %t_order.txt --shuffle-sections='*=3' %t.o -o %t3.out
```
Additional `RUN:` lines not repeated here: 12.

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`, `echo`.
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
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`, `not`, `echo`
- Lit command count: `22`.
- Check prefixes/signals: `CHECK`, `CHECK-NEXT`, `SHUFFLE1`, `SHUFFLE2`, `SHUFFLE3`, `SHUFFLE-1`, `SHUFFLE4`, `USAGE`, `INVALID`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- sections: `.text`.
- symbols/labels: `_start`, `foo`, `bar`, `zed`.
