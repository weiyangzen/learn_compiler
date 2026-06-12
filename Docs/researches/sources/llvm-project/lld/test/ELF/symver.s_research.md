# Research: sources/llvm-project/lld/test/ELF/symver.s

## Purpose
validates symbol version parsing and resolution. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64`, `-shared`, `--soname=def1.so`, `--version-script=%t/ver`, `--soname=hid1.so`, `--dyn-syms`, `--soname=t`, `-r`, `-d`, `--no-show-raw-insn`, `--wrap=foo` and 2 more.
- Relocation records named in the test: `R_X86_64_JUMP_SLOT`.
- ELF sections inspected or constructed: `.text`, `.rela.plt`, `.dynsym`.
- Assembler-defined or checked symbol data includes: `foo`, `foo@@@v1`, `foo_v1`, `foo@v1`, `foo@@@v2`, `__wrap_foo`, `__wrap_foo_v1`, `__wrap_foo@v1`.
- Assembler directives used as data structures: `.symver`, `.protected`, `.weak`, `.globl`, `.globl`, `.symver`, `.weak`, `.symver`, `.globl`, `.globl`, `.symver`.
- FileCheck prefixes encode expected output contracts: `DUP`, `PROTECTED`, `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`, `UNDEF`, `CHECK3`, `DIS3`, `CHECK3-NEXT`, `CHECK3-EMPTY`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
split-file %s %t
llvm-mc -filetype=obj -triple=x86_64 %t/ref.s -o %t/ref.o
llvm-mc -filetype=obj -triple=x86_64 %t/ref1.s -o %t/ref1.o
llvm-mc -filetype=obj -triple=x86_64 %t/ref1p.s -o %t/ref1p.o
llvm-mc -filetype=obj -triple=x86_64 %t/ref1w.s -o %t/ref1w.o
llvm-mc -filetype=obj -triple=x86_64 %t/def1.s -o %t/def1.o
llvm-mc -filetype=obj -triple=x86_64 %t/def1w.s -o %t/def1w.o
llvm-mc -filetype=obj -triple=x86_64 %t/hid1.s -o %t/hid1.o
llvm-mc -filetype=obj -triple=x86_64 %t/hid1w.s -o %t/hid1w.o
llvm-mc -filetype=obj -triple=x86_64 %t/def2.s -o %t/def2.o
```
Additional `RUN:` lines not repeated here: 38.

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `llvm-readelf`, `FileCheck`, `not`.
- target triples/features visible in commands: `x86_64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `llvm-readelf`, `FileCheck`, `not`
- Lit command count: `48`.
- Check prefixes/signals: `DUP`, `PROTECTED`, `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`, `UNDEF`, `CHECK3`, `DIS3`, `CHECK3-NEXT`, `CHECK3-EMPTY`, `CHECK4`, `CHECK4-NEXT`, `CHECK4-EMPTY`, `CHECK5`, `CHECK5-NEXT`, `CHECK5-EMPTY` and 9 more
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.
- Uses disassembly bytes/instructions as a correctness signal.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_X86_64_JUMP_SLOT`.
- sections: `.text`, `.rela.plt`, `.dynsym`.
- symbols/labels: `foo`, `foo@@@v1`, `foo_v1`, `foo@v1`, `foo@@@v2`, `__wrap_foo`, `__wrap_foo_v1`, `__wrap_foo@v1`.
