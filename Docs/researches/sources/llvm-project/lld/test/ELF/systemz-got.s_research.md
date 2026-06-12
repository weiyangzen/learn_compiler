# Research: sources/llvm-project/lld/test/ELF/systemz-got.s

## Purpose
validates SystemZ GOT and relocation relaxation behavior. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=s390x-unknown-linux`, `-shared`, `-soname=%t2.so`, `-dynamic-linker`, `-S`, `-r`.
- Relocation records named in the test: `R_390_GLOB_DAT`.
- ELF sections inspected or constructed: `.got`, `.rela.dyn`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.global`.
- FileCheck prefixes encode expected output contracts: `CHECK`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=s390x-unknown-linux %s -o %t.o
llvm-mc -filetype=obj -triple=s390x-unknown-linux %p/Inputs/shared.s -o %t2.o
ld.lld -shared %t2.o -soname=%t2.so -o %t2.so
ld.lld -dynamic-linker /lib/ld64.so.1 %t.o %t2.so -o %t
llvm-readelf -S -r  %t | FileCheck %s
```

## Dependencies
- lit feature requirements: `systemz`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- target triples/features visible in commands: `s390x-unknown-linux`.
- auxiliary input paths referenced by commands: `%p/Inputs/shared.s`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- references auxiliary inputs in the command stream: `%p/Inputs/shared.s`.
- covers target triples: `s390x-unknown-linux`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `systemz`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`
- Lit command count: `5`.
- Check prefixes/signals: `CHECK`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_390_GLOB_DAT`.
- sections: `.got`, `.rela.dyn`.
- symbols/labels: `_start`.
