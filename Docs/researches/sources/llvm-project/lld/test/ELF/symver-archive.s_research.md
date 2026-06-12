# Research: sources/llvm-project/lld/test/ELF/symver-archive.s

## Purpose
validates symbol version parsing and resolution. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-pc-linux`, `-f`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `x`, `xx`.
- Assembler directives used as data structures: `.globl`, `.type`, `.globl`.
- FileCheck prefixes encode expected output contracts: `ERR`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- package or group inputs to exercise archive extraction and group rescanning rules.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t1
rm -f %t.a
llvm-ar rcs %t.a %t1
llvm-mc -filetype=obj -triple=x86_64-pc-linux %S/Inputs/symver-archive1.s -o %t2.o
llvm-mc -filetype=obj -triple=x86_64-pc-linux %S/Inputs/symver-archive2.s -o %t3.o
ld.lld -o /dev/null %t2.o %t3.o %t.a
not ld.lld -o /dev/null %t2.o %t3.o %t1 2>&1 | FileCheck %s --check-prefix=ERR
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-ar`, `FileCheck`, `not`, `rm`.
- target triples/features visible in commands: `x86_64-pc-linux`.
- auxiliary input paths referenced by commands: `%S/Inputs/symver-archive1.s`, `%S/Inputs/symver-archive2.s`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- references auxiliary inputs in the command stream: `%S/Inputs/symver-archive1.s`, `%S/Inputs/symver-archive2.s`.
- covers target triples: `x86_64-pc-linux`.

## Risks
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-ar`, `FileCheck`, `not`, `rm`
- Lit command count: `7`.
- Check prefixes/signals: `ERR`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.

Key tokens watched by the test include:
- sections: `.text`.
- symbols/labels: `x`, `xx`.
