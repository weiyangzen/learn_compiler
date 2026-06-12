# Research: sources/llvm-project/lld/test/ELF/rodynamic.s

## Purpose
validates read-only dynamic section placement. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `--dynamic-table`, `-check-prefix=DEFDEBUG`, `--sections`, `-check-prefix=DEFSEC`, `-z`, `-check-prefix=RODEBUG`, `-check-prefix=ROSEC`.
- ELF sections inspected or constructed: `.dynamic`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.globl`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc %s -o %t.o -filetype=obj -triple=x86_64-pc-linux
llvm-mc %p/Inputs/rodynamic.s -o %t.so.o -filetype=obj -triple=x86_64-pc-linux
ld.lld -shared %t.so.o -o %t.so
ld.lld %t.o %t.so -o %t.exe
llvm-readobj --dynamic-table %t.exe | FileCheck -check-prefix=DEFDEBUG %s
llvm-readobj --sections %t.exe | FileCheck -check-prefix=DEFSEC %s
ld.lld -shared -z rodynamic %t.so.o -o %t.so
ld.lld -z rodynamic %t.o %t.so -o %t.exe
llvm-readobj --dynamic-table %t.exe | FileCheck -check-prefix=RODEBUG %s
llvm-readobj --sections %t.exe | FileCheck -check-prefix=ROSEC %s
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- target triples/features visible in commands: `x86_64-pc-linux`.
- auxiliary input paths referenced by commands: `%p/Inputs/rodynamic.s`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- references auxiliary inputs in the command stream: `%p/Inputs/rodynamic.s`.
- covers target triples: `x86_64-pc-linux`.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`
- Lit command count: `10`.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- sections: `.dynamic`.
- symbols/labels: `_start`.
