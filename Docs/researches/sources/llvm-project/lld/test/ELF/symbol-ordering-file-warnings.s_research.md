# Research: sources/llvm-project/lld/test/ELF/symbol-ordering-file-warnings.s

## Purpose
validates symbol-ordering-file layout control and warnings. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `--symbol-ordering-file`, `--unresolved-symbols=ignore-all`, `--no-warn-symbol-ordering`, `--warn-symbol-ordering`, `--gc-sections`, `--icf=all`, `--fatal-warnings`, `-T`, `-f`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `_start`, `comdat`, `discard`, `gc`, `glob_or_wk`, `icf1`, `icf2`, `multi`.
- Assembler directives used as data structures: `.section`, `.global`, `.comm`, `.section`, `.weak`, `.section`, `.global`, `.section`, `.global`, `.section`, `.weak`, `.section`.
- FileCheck prefixes encode expected output contracts: `WARN`, `MISSING`, `SHARED`, `ABSOLUTE`, `GC`, `SYNTHETIC`, `DISCARD`, `COMDAT`, `MULTI`, `SAMESYM`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- package or group inputs to exercise archive extraction and group rescanning rules.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t1.o
llvm-mc -filetype=obj -triple=x86_64-pc-linux %S/Inputs/symbol-ordering-file-warnings1.s -o %t2.o
llvm-mc -filetype=obj -triple=x86_64-pc-linux %S/Inputs/symbol-ordering-file-warnings2.s -o %t3.o
ld.lld -shared %t2.o -o %t.so
echo "missing" > %t-order-missing.txt
ld.lld %t1.o -o %t --symbol-ordering-file %t-order-missing.txt \
  --unresolved-symbols=ignore-all 2>&1 | FileCheck %s --check-prefixes=WARN,MISSING
ld.lld %t1.o -o %t --symbol-ordering-file %t-order-missing.txt \
  --unresolved-symbols=ignore-all --no-warn-symbol-ordering 2>&1 | count 0
ld.lld %t1.o -o %t --symbol-ordering-file %t-order-missing.txt \
```
Additional `RUN:` lines not repeated here: 52.

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-ar`, `FileCheck`, `not`, `rm`, `echo`.
- target triples/features visible in commands: `x86_64-pc-linux`.
- auxiliary input paths referenced by commands: `%S/Inputs/symbol-ordering-file-warnings1.s`, `%S/Inputs/symbol-ordering-file-warnings2.s`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- references auxiliary inputs in the command stream: `%S/Inputs/symbol-ordering-file-warnings1.s`, `%S/Inputs/symbol-ordering-file-warnings2.s`.
- covers target triples: `x86_64-pc-linux`.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-ar`, `FileCheck`, `not`, `rm`, `echo`
- Lit command count: `62`.
- Check prefixes/signals: `WARN`, `MISSING`, `SHARED`, `ABSOLUTE`, `GC`, `SYNTHETIC`, `DISCARD`, `COMDAT`, `MULTI`, `SAMESYM`, `UNDEFINED`, `MISSING2`, `WARN-NOT`

Key tokens watched by the test include:
- sections: `.text`.
- symbols/labels: `_start`, `comdat`, `discard`, `gc`, `glob_or_wk`, `icf1`, `icf2`, `multi`.
