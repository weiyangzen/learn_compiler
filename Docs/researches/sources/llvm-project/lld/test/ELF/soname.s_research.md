# Research: sources/llvm-project/lld/test/ELF/soname.s

## Purpose
validates DT_SONAME emission and command-line handling. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `-soname=bar`, `--soname=bar`, `--dynamic-table`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.global`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NOT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o
ld.lld %t.o -shared -soname=bar -o %t.so
ld.lld %t.o -shared --soname=bar -o %t2.so
ld.lld %t.o %t.so %t2.so -o %t
llvm-readobj --dynamic-table %t | FileCheck %s
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- target triples/features visible in commands: `x86_64-pc-linux`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64-pc-linux`.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`
- Lit command count: `5`.
- Check prefixes/signals: `CHECK`, `CHECK-NOT`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- symbols/labels: `_start`.
