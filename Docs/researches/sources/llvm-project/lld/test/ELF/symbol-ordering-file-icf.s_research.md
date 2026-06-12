# Research: sources/llvm-project/lld/test/ELF/symbol-ordering-file-icf.s

## Purpose
validates symbol-ordering-file layout control and warnings. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-pc-linux`, `--icf=all`, `--symbol-ordering-file`, `-shared`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `foo`, `bar`, `zed`.
- Assembler directives used as data structures: `.section`, `.align`, `.global`, `.section`, `.global`, `.section`, `.global`.
- FileCheck prefixes encode expected output contracts: `CHECK-DAG`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o
echo "zed" > %t.order
echo "bar" >> %t.order
echo "foo" >> %t.order
ld.lld --icf=all --symbol-ordering-file %t.order -shared %t.o -o %t.so
llvm-nm %t.so | FileCheck %s
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-nm`, `FileCheck`, `echo`.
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
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-nm`, `FileCheck`, `echo`
- Lit command count: `6`.
- Check prefixes/signals: `CHECK-DAG`

Key tokens watched by the test include:
- sections: `.text`.
- symbols/labels: `foo`, `bar`, `zed`.
