# Research: sources/llvm-project/lld/test/ELF/shared-ppc64.s

## Purpose
validates shared object interaction, dynamic sections, and exported symbol behavior. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=powerpc64le-unknown-linux`, `-shared`, `-dynamic-linker`, `-rpath`, `--export-dynamic`, `--dynamic-table`, `-S`, `-triple=powerpc64-unknown-linux`.
- ELF sections inspected or constructed: `.rela.dyn`, `.data`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.global`, `.quad`, `.quad`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %s -o %t.o
llvm-mc -filetype=obj -triple=powerpc64le-unknown-linux %p/Inputs/shared.s -o %t2.o
ld.lld -shared %t2.o -o %t2.so
ld.lld -dynamic-linker /lib64/ld64.so.1 -rpath foo -rpath bar --export-dynamic %t.o %t2.so -o %t
llvm-readobj --dynamic-table -S %t | FileCheck %s
llvm-mc -filetype=obj -triple=powerpc64-unknown-linux %s -o %t.o
llvm-mc -filetype=obj -triple=powerpc64-unknown-linux %p/Inputs/shared.s -o %t2.o
ld.lld -shared %t2.o -o %t2.so
ld.lld -dynamic-linker /lib64/ld64.so.1 -rpath foo -rpath bar --export-dynamic %t.o %t2.so -o %t
llvm-readobj --dynamic-table -S %t | FileCheck %s
```

## Dependencies
- lit feature requirements: `ppc`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- target triples/features visible in commands: `powerpc64le-unknown-linux`, `powerpc64-unknown-linux`.
- auxiliary input paths referenced by commands: `%p/Inputs/shared.s`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- references auxiliary inputs in the command stream: `%p/Inputs/shared.s`.
- covers target triples: `powerpc64le-unknown-linux`, `powerpc64-unknown-linux`.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `ppc`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`
- Lit command count: `10`.
- Check prefixes/signals: `CHECK`, `CHECK-NEXT`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- sections: `.rela.dyn`, `.data`.
- symbols/labels: `_start`.
