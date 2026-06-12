# Research: sources/llvm-project/lld/test/ELF/shlib-undefined-shared.s

## Purpose
validates shared object interaction, dynamic sections, and exported symbol behavior. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-linux-gnu`, `-shared`, `-version-script`, `-g`, `-allow-empty`.
- Assembler-defined or checked symbol data includes: `should_not_be_exported`.
- Assembler directives used as data structures: `.globl`.
- FileCheck prefixes encode expected output contracts: `CHECK-NOT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-linux-gnu -o %t1.o %S/Inputs/shlib-undefined-ref.s
ld.lld -shared -o %t1.so %t1.o
llvm-mc -filetype=obj -triple=x86_64-linux-gnu -o %t2.o %s
echo "{ local: *; };" > %t.script
ld.lld -shared -version-script %t.script -o %t2.so %t2.o %t1.so
llvm-nm -g %t2.so | FileCheck -allow-empty %s
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-nm`, `FileCheck`, `echo`.
- target triples/features visible in commands: `x86_64-linux-gnu`.
- auxiliary input paths referenced by commands: `%S/Inputs/shlib-undefined-ref.s`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- references auxiliary inputs in the command stream: `%S/Inputs/shlib-undefined-ref.s`.
- covers target triples: `x86_64-linux-gnu`.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-nm`, `FileCheck`, `echo`
- Lit command count: `6`.
- Check prefixes/signals: `CHECK-NOT`

Key tokens watched by the test include:
- symbols/labels: `should_not_be_exported`.
