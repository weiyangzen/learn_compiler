# Research: sources/llvm-project/lld/test/ELF/stack-tagging-cfi.s

## Purpose
validates stack tagging metadata with CFI/exception data. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple`, `-mattr=+mte`, `--eh-frame-hdr`, `--dwarf=frames`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `WithUnwind`, `.Lfunc_end0`.
- Assembler directives used as data structures: `.globl`, `.p2align`, `.type`, `.cfi_startproc`, `.cfi_mte_tagged_frame`, `.size`, `.cfi_endproc`.
- FileCheck prefixes encode expected output contracts: `CHECK`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple aarch64 -mattr=+mte %s -o %t.o
ld.lld --eh-frame-hdr %t.o -o %t
llvm-objdump --dwarf=frames %t | FileCheck %s
```

## Dependencies
- lit feature requirements: `aarch64`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- target triples/features visible in commands: `aarch64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `aarch64`.

## Risks
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `aarch64`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`
- Lit command count: `3`.
- Check prefixes/signals: `CHECK`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- sections: `.text`.
- symbols/labels: `WithUnwind`, `.Lfunc_end0`.
