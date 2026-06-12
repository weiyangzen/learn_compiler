# Research: sources/llvm-project/lld/test/ELF/sectionstart-noallochdr.s

## Purpose
validates --section-start placement behavior. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-pc-linux`, `--image-base=0`, `--section-start`, `--section-headers`.
- ELF sections inspected or constructed: `.data`, `.bss`, `.text`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.globl`, `.long`, `.zero`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o
ld.lld %t.o --image-base=0 --section-start .data=0x20 \
--section-start .bss=0x30 --section-start .text=0x10 -o %t1
llvm-objdump --section-headers %t1 | FileCheck %s
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- target triples/features visible in commands: `x86_64-pc-linux`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64-pc-linux`.

## Risks
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`
- Lit command count: `4`.
- Check prefixes/signals: `CHECK`, `CHECK-NEXT`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- sections: `.data`, `.bss`, `.text`.
- symbols/labels: `_start`.
