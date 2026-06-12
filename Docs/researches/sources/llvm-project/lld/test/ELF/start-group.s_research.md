# Research: sources/llvm-project/lld/test/ELF/start-group.s

## Purpose
validates archive group rescanning behavior. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64`, `--start-group`, `--end-group`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.globl`.
- FileCheck prefixes encode expected output contracts: `NESTED`, `END`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- package or group inputs to exercise archive extraction and group rescanning rules.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o
not ld.lld --start-group --start-group %t.o 2>&1 | FileCheck %s --check-prefix=NESTED
not ld.lld --end-group 2>&1 | FileCheck %s --check-prefix=END
not ld.lld '-)' 2>&1 | FileCheck %s --check-prefix=END
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `FileCheck`, `not`.
- target triples/features visible in commands: `x86_64`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- covers target triples: `x86_64`.

## Risks
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `FileCheck`, `not`
- Lit command count: `4`.
- Check prefixes/signals: `NESTED`, `END`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.

Key tokens watched by the test include:
- symbols/labels: `_start`.
