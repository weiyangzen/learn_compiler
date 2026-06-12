# Research: sources/llvm-project/lld/test/ELF/start-lib.s

## Purpose
validates --start-lib archive-like object grouping. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-unknown-linux`, `--symbols`, `-u`, `--start-lib`, `-check-prefix=NESTED-LIB`, `--start-group`, `-check-prefix=LIB-IN-GROUP`, `--end-lib`, `-check-prefix=END`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.globl`.
- FileCheck prefixes encode expected output contracts: `TEST1`, `TEST2`, `TEST3`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- package or group inputs to exercise archive extraction and group rescanning rules.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1.o
llvm-mc -filetype=obj -triple=x86_64-unknown-linux \
  %p/Inputs/start-lib1.s -o %t2.o
llvm-mc -filetype=obj -triple=x86_64-unknown-linux \
  %p/Inputs/start-lib2.s -o %t3.o
llvm-mc -filetype=obj -triple=x86_64-unknown-linux \
  %p/Inputs/eager.s -o %t-eager.o
ld.lld -o %t3 %t1.o %t2.o %t3.o %t-eager.o
llvm-readobj --symbols %t3 | FileCheck --check-prefix=TEST1 %s
ld.lld -o %t3 %t1.o -u bar --start-lib %t2.o %t3.o %t-eager.o
```
Additional `RUN:` lines not repeated here: 6.

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`.
- target triples/features visible in commands: `x86_64-unknown-linux`.
- auxiliary input paths referenced by commands: `%p/Inputs/start-lib1.s`, `%p/Inputs/start-lib2.s`, `%p/Inputs/eager.s`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- references auxiliary inputs in the command stream: `%p/Inputs/start-lib1.s`, `%p/Inputs/start-lib2.s`, `%p/Inputs/eager.s`.
- covers target triples: `x86_64-unknown-linux`.

## Risks
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `not`
- Lit command count: `16`.
- Check prefixes/signals: `TEST1`, `TEST2`, `TEST3`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- symbols/labels: `_start`.
