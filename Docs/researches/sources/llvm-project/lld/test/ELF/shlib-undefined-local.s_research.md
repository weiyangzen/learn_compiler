# Research: sources/llvm-project/lld/test/ELF/shlib-undefined-local.s

## Purpose
validates diagnostics and policy for undefined references from shared libraries. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-linux-gnu`, `-shared`, `-version-script`.
- Assembler-defined or checked symbol data includes: `should_not_be_exported`, `_start`.
- Assembler directives used as data structures: `.globl`, `.globl`.
- FileCheck prefixes encode expected output contracts: `ERR`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-linux-gnu -o %t1.o %S/Inputs/shlib-undefined-ref.s
ld.lld -shared -o %t.so %t1.o
llvm-mc -filetype=obj -triple=x86_64-linux-gnu -o %t2.o %s
echo "{ local: *; };" > %t.script
not ld.lld -version-script %t.script %t2.o %t.so -o /dev/null 2>&1 | FileCheck %s --check-prefix=ERR
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`.
- target triples/features visible in commands: `x86_64-linux-gnu`.
- auxiliary input paths referenced by commands: `%S/Inputs/shlib-undefined-ref.s`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- references auxiliary inputs in the command stream: `%S/Inputs/shlib-undefined-ref.s`.
- covers target triples: `x86_64-linux-gnu`.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `FileCheck`, `not`, `echo`
- Lit command count: `5`.
- Check prefixes/signals: `ERR`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.

Key tokens watched by the test include:
- symbols/labels: `should_not_be_exported`, `_start`.
