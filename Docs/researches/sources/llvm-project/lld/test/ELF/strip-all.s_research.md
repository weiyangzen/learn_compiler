# Research: sources/llvm-project/lld/test/ELF/strip-all.s

## Purpose
validates --strip-all removal of symbol/debug data. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-unknown-linux`, `--section-headers`, `--strip-all`, `-r`, `-s`, `--emit-relocs`.
- ELF sections inspected or constructed: `.symtab`, `.shstrtab`, `.strtab`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.globl`.
- FileCheck prefixes encode expected output contracts: `ERR`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o
ld.lld %t.o -o %t1
llvm-objdump --section-headers %t1 | FileCheck %s --check-prefix BEFORE
ld.lld %t.o --strip-all -o %t1
llvm-objdump --section-headers %t1 | FileCheck %s --check-prefix AFTER
ld.lld %t.o --strip-all -r -o %t1
llvm-objdump --section-headers %t1 | FileCheck %s --check-prefix BEFORE
ld.lld %t.o -s -o %t1
llvm-objdump --section-headers %t1 | FileCheck %s --check-prefix AFTER
not ld.lld %t.o --strip-all --emit-relocs -o /dev/null 2>&1 | FileCheck --check-prefix=ERR %s
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- target triples/features visible in commands: `x86_64-unknown-linux`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64-unknown-linux`.

## Risks
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`
- Lit command count: `10`.
- Check prefixes/signals: `ERR`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- sections: `.symtab`, `.shstrtab`, `.strtab`.
- symbols/labels: `_start`.
