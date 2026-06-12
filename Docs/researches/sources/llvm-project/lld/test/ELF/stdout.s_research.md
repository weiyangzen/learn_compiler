# Research: sources/llvm-project/lld/test/ELF/stdout.s

## Purpose
validates output-to-stdout behavior. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-d`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.globl`.
- FileCheck prefixes encode expected output contracts: `CHECK`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o
env LLD_IN_TEST=2 ld.lld %t.o -o - > %t1
llvm-objdump -d %t1 | FileCheck %s
ld.lld %t.o -o %t2
diff %t1 %t2
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `env`.
- target triples/features visible in commands: `x86_64-unknown-linux`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64-unknown-linux`.

## Risks
- The main risk is changing linker output formatting or default layout in a way that invalidates the embedded `FileCheck` contract.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `env`
- Lit command count: `5`.
- Check prefixes/signals: `CHECK`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- symbols/labels: `_start`.
