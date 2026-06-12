# Research: sources/llvm-project/lld/test/ELF/retain-symbols-file.s

## Purpose
validates symbol retention and undefined symbol handling under strip/export controls. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-pc-linux`, `--hash-style=sysv`, `-shared`, `--retain-symbols-file=%t_retain.txt`, `--dyn-symbols`, `--retain-symbols-file`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `_start`, `foo`, `bar`, `zed`, `loc`.
- Assembler directives used as data structures: `.globl`, `.globl`, `.type`, `.globl`, `.type`, `.globl`, `.type`, `.type`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t
echo "bar" > %t_retain.txt
echo "foo" >> %t_retain.txt
ld.lld --hash-style=sysv -shared --retain-symbols-file=%t_retain.txt %t -o %t2
llvm-readobj --dyn-symbols %t2 | FileCheck %s
ld.lld --hash-style=sysv -shared --retain-symbols-file %t_retain.txt %t -o %t2
llvm-readobj --dyn-symbols %t2 | FileCheck %s
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `echo`.
- target triples/features visible in commands: `x86_64-pc-linux`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64-pc-linux`.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `echo`
- Lit command count: `7`.
- Check prefixes/signals: `CHECK`, `CHECK-NEXT`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- sections: `.text`.
- symbols/labels: `_start`, `foo`, `bar`, `zed`, `loc`.
