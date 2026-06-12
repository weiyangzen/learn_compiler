# Research: sources/llvm-project/lld/test/ELF/start-lib-comdat.s

## Purpose
validates --start-lib archive-like object grouping. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `--start-lib`, `--end-lib`, `--dyn-syms`.
- Assembler-defined or checked symbol data includes: `zed`.
- Assembler directives used as data structures: `.section`, `.global`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- package or group inputs to exercise archive extraction and group rescanning rules.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t1.o
llvm-mc -filetype=obj -triple=x86_64-pc-linux \
  %p/Inputs/start-lib-comdat.s -o %t2.o
ld.lld -shared -o %t3 %t1.o --start-lib %t2.o --end-lib
llvm-readobj --dyn-syms %t3 | FileCheck %s
ld.lld -shared -o %t3 --start-lib %t2.o --end-lib %t1.o
llvm-readobj --dyn-syms %t3 | FileCheck %s
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- target triples/features visible in commands: `x86_64-pc-linux`.
- auxiliary input paths referenced by commands: `%p/Inputs/start-lib-comdat.s`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- references auxiliary inputs in the command stream: `%p/Inputs/start-lib-comdat.s`.
- covers target triples: `x86_64-pc-linux`.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`
- Lit command count: `7`.
- Check prefixes/signals: `CHECK`, `CHECK-NEXT`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- symbols/labels: `zed`.
