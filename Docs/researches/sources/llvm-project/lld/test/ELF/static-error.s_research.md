# Research: sources/llvm-project/lld/test/ELF/static-error.s

## Purpose
validates static-linking diagnostics. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `-static`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.global`.
- FileCheck prefixes encode expected output contracts: `CHECK`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-pc-linux %S/Inputs/shared.s -o %t.o
ld.lld -shared -o %t.so %t.o
llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o
ld.lld -o /dev/null %t.o %t.so
not ld.lld -o /dev/null -static %t.o %t.so 2>&1 | FileCheck %s --implicit-check-not=error:
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- target triples/features visible in commands: `x86_64-pc-linux`.
- auxiliary input paths referenced by commands: `%S/Inputs/shared.s`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- references auxiliary inputs in the command stream: `%S/Inputs/shared.s`.
- covers target triples: `x86_64-pc-linux`.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `FileCheck`, `not`
- Lit command count: `5`.
- Check prefixes/signals: `CHECK`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.

Key tokens watched by the test include:
- symbols/labels: `_start`.
