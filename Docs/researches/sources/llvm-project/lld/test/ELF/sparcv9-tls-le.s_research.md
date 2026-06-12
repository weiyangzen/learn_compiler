# Research: sources/llvm-project/lld/test/ELF/sparcv9-tls-le.s

## Purpose
validates TLS local-exec model relocation sequences. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=sparcv9`, `-d`, `--no-show-raw-insn`.
- ELF sections inspected or constructed: `.tbss`.
- Assembler-defined or checked symbol data includes: `a`, `b`.
- Assembler directives used as data structures: `.section`, `.globl`, `.zero`.
- FileCheck prefixes encode expected output contracts: `LE`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=sparcv9 %s -o %t.o
ld.lld %t.o -o %t
llvm-objdump -d --no-show-raw-insn %t | FileCheck --check-prefix=LE %s
```

## Dependencies
- lit feature requirements: `sparc`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- target triples/features visible in commands: `sparcv9`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `sparcv9`.

## Risks
- TLS model tests can regress silently if relaxation changes preserve symbols but alter dynamic relocations, GOT entries, or descriptor call sequences.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `sparc`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`
- Lit command count: `3`.
- Check prefixes/signals: `LE`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- sections: `.tbss`.
- symbols/labels: `a`, `b`.
