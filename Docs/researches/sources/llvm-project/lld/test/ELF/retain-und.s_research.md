# Research: sources/llvm-project/lld/test/ELF/retain-und.s

## Purpose
validates symbol retention and undefined symbol handling under strip/export controls. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-pc-linux`, `-shared`, `--version-script`, `--retain-symbols-file`, `-r`.
- Relocation records named in the test: `R_X86_64_64`.
- ELF sections inspected or constructed: `.rela.dyn`, `.data`.
- Assembler-defined or checked symbol data includes: `foo`.
- Assembler directives used as data structures: `.quad`, `.weak`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o
echo  > %t.retain
echo "{ local: *; }; " > %t.script
ld.lld -shared --version-script %t.script %t.o -o %t1.so
ld.lld -shared --retain-symbols-file %t.retain %t.o -o %t2.so
llvm-readobj -r %t1.so | FileCheck %s
llvm-readobj -r %t2.so | FileCheck %s
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `echo`.
- target triples/features visible in commands: `x86_64-pc-linux`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64-pc-linux`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `echo`
- Lit command count: `7`.
- Check prefixes/signals: `CHECK`, `CHECK-NEXT`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_X86_64_64`.
- sections: `.rela.dyn`, `.data`.
- symbols/labels: `foo`.
