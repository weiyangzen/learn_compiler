# Research: sources/llvm-project/lld/test/ELF/shlib-undefined-archive.s

## Purpose
validates diagnostics and policy for undefined references from shared libraries. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-linux-gnu`, `-shared`, `-f`, `-D`.
- Assembler-defined or checked symbol data includes: `foo`.
- Assembler directives used as data structures: `.globl`.
- FileCheck prefixes encode expected output contracts: `CHECK`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- package or group inputs to exercise archive extraction and group rescanning rules.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
echo '.globl foo' | llvm-mc -filetype=obj -triple=x86_64-linux-gnu -o %t1.o -
ld.lld -shared -o %t.so %t1.o
llvm-mc -filetype=obj -triple=x86_64-linux-gnu -o %t2.o %s
rm -f %t.a
llvm-ar cru %t.a %t2.o
ld.lld -o %t.exe %t.so %t.a
llvm-nm -D %t.exe | FileCheck %s
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-ar`, `llvm-nm`, `FileCheck`, `rm`, `echo`.
- target triples/features visible in commands: `x86_64-linux-gnu`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64-linux-gnu`.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-ar`, `llvm-nm`, `FileCheck`, `rm`, `echo`
- Lit command count: `7`.
- Check prefixes/signals: `CHECK`

Key tokens watched by the test include:
- symbols/labels: `foo`.
