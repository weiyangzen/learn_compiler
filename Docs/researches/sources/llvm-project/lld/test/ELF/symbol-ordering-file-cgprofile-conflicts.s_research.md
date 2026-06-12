# Research: sources/llvm-project/lld/test/ELF/symbol-ordering-file-cgprofile-conflicts.s

## Purpose
validates RISC-V global pointer and small-data relaxation behavior. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-e`, `--no-call-graph-profile-sort`, `--numeric-sort`, `-f`, `--symbol-ordering-file`, `--call-graph-ordering-file`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `C`, `B`, `A`, `D`, `Aa`.
- Assembler directives used as data structures: `.section`, `.section`, `.globl`, `.section`, `.globl`, `.section`, `.globl`.
- FileCheck prefixes encode expected output contracts: `NO_ORDERING`, `CALL_GRAPH`, `SYMBOL_ORDER`, `CHECK`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o
ld.lld -e A %t.o --no-call-graph-profile-sort -o %t
llvm-nm --numeric-sort %t | FileCheck %s --check-prefix=NO_ORDERING
ld.lld -e A %t.o -o %t
llvm-nm --numeric-sort %t | FileCheck %s --check-prefix=CALL_GRAPH
rm -f %t.symbol_order
echo "C" >> %t.symbol_order
echo "B" >> %t.symbol_order
echo "D" >> %t.symbol_order
echo "A" >> %t.symbol_order
```
Additional `RUN:` lines not repeated here: 9.

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-nm`, `FileCheck`, `not`, `rm`, `echo`.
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
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-nm`, `FileCheck`, `not`, `rm`, `echo`
- Lit command count: `19`.
- Check prefixes/signals: `NO_ORDERING`, `CALL_GRAPH`, `SYMBOL_ORDER`, `CHECK`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.

Key tokens watched by the test include:
- sections: `.text`.
- symbols/labels: `C`, `B`, `A`, `D`, `Aa`.
