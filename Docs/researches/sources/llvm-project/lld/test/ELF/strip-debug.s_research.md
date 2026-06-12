# Research: sources/llvm-project/lld/test/ELF/strip-debug.s

## Purpose
validates --strip-debug handling. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-unknown-linux`, `--strip-debug`, `--sections`, `-S`, `--strip-all`.
- Assembler directives used as data structures: `.section`, `.quad`.
- FileCheck prefixes encode expected output contracts: `CHECK-NOT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t
ld.lld %t -o %t2 --strip-debug
llvm-readobj --sections %t2 | FileCheck %s
ld.lld %t -o %t2 -S
llvm-readobj --sections %t2 | FileCheck %s
ld.lld %t -o %t2 --strip-all
llvm-readobj --sections %t2 | FileCheck %s
```

## Dependencies
- lit feature requirements: `x86, zlib`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- target triples/features visible in commands: `x86_64-unknown-linux`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64-unknown-linux`.

## Risks
- The main risk is changing linker output formatting or default layout in a way that invalidates the embedded `FileCheck` contract.

## Test and Build Signals
- `REQUIRES`: `x86, zlib`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`
- Lit command count: `7`.
- Check prefixes/signals: `CHECK-NOT`
- Uses ELF metadata dumps as a correctness signal.
