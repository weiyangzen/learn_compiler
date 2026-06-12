# Research: sources/llvm-project/lld/test/ELF/shared.s

## Purpose
validates shared object interaction, dynamic sections, and exported symbol behavior. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=i686-unknown-linux`, `--hash-style=sysv`, `-shared`, `-soname=t2.so`, `-S`, `-dynamic-linker`, `-rpath`, `--export-dynamic`, `-l`, `--dynamic-table`, `--symbols` and 3 more.
- ELF sections inspected or constructed: `.symtab`, `.interp`, `.dynsym`, `.dynstr`, `.rel.dyn`, `.dynamic`, `.text`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.global`, `.long`, `.long`.
- FileCheck prefixes encode expected output contracts: `SO`, `DONT_EXPORT`, `SO-NEXT`, `CHECK`, `CHECK-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=i686-unknown-linux %s -o %t.o
llvm-mc -filetype=obj -triple=i686-unknown-linux %p/Inputs/shared.s -o %t2.o
ld.lld --hash-style=sysv -shared %t2.o -soname=t2.so -o %t2.so
llvm-readobj -S %t2.so | FileCheck --check-prefix=SO %s
ld.lld --hash-style=sysv -dynamic-linker /lib64/ld-linux-x86-64.so.2 -rpath foo -rpath bar --export-dynamic %t.o %t2.so -o %t
llvm-readobj -S -l --dynamic-table --symbols --dyn-syms --section-data --hash-table %t | FileCheck %s
ld.lld --hash-style=sysv %t.o %t2.so %t2.so -o %t2
llvm-readobj --dyn-syms %t2 | FileCheck --check-prefix=DONT_EXPORT %s
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- target triples/features visible in commands: `i686-unknown-linux`.
- auxiliary input paths referenced by commands: `%p/Inputs/shared.s`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- references auxiliary inputs in the command stream: `%p/Inputs/shared.s`.
- covers target triples: `i686-unknown-linux`.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`
- Lit command count: `8`.
- Check prefixes/signals: `SO`, `DONT_EXPORT`, `SO-NEXT`, `CHECK`, `CHECK-NEXT`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- sections: `.symtab`, `.interp`, `.dynsym`, `.dynstr`, `.rel.dyn`, `.dynamic`, `.text`.
- symbols/labels: `_start`.
