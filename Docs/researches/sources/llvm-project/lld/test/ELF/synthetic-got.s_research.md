# Research: sources/llvm-project/lld/test/ELF/synthetic-got.s

## Purpose
validates synthetic GOT symbols and layout. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-unknown-linux`, `--hash-style=sysv`, `-shared`, `--script`, `--section-headers`, `-s`, `--section=.got`, `--section=.got.plt`, `--section=.mygot`.
- ELF sections inspected or constructed: `.got`, `.got.plt`.
- FileCheck prefixes encode expected output contracts: `GOT`, `GOTDATA`, `MYGOT`, `MYGOTDATA`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o
echo "SECTIONS { }" > %t0.script
ld.lld --hash-style=sysv -shared %t.o -o %t0.out --script %t0.script
llvm-objdump --section-headers %t0.out | FileCheck %s --check-prefix=GOT
llvm-objdump -s --section=.got --section=.got.plt %t0.out \
  | FileCheck %s --check-prefix=GOTDATA
echo "SECTIONS { .mygot : { *(.got) *(.got.plt) } }" > %t1.script
ld.lld --hash-style=sysv -shared %t.o -o %t1.out --script %t1.script
llvm-objdump --section-headers %t1.out | FileCheck %s --check-prefix=MYGOT
llvm-objdump -s --section=.mygot %t1.out | FileCheck %s --check-prefix=MYGOTDATA
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `echo`.
- target triples/features visible in commands: `x86_64-unknown-linux`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64-unknown-linux`.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `echo`
- Lit command count: `10`.
- Check prefixes/signals: `GOT`, `GOTDATA`, `MYGOT`, `MYGOTDATA`
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- sections: `.got`, `.got.plt`.
