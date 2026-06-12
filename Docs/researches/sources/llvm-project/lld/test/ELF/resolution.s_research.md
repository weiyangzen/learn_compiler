# Research: sources/llvm-project/lld/test/ELF/resolution.s

## Purpose
validates ELF symbol resolution behavior across definitions, undefineds, archives, and shared objects. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-pc-linux`, `-discard-all`, `--symbols`.
- ELF sections inspected or constructed: `.symtab`.
- Assembler-defined or checked symbol data includes: `_start`, `RegularWeak_with_RegularWeak`, `RegularWeak_with_RegularStrong`, `RegularStrong_with_RegularWeak`, `RegularWeak_with_UndefWeak`, `RegularWeak_with_UndefStrong`, `RegularStrong_with_UndefWeak`, `RegularStrong_with_UndefStrong`, `RegularWeak_with_CommonStrong`, `RegularStrong_with_CommonStrong`, `UndefWeak_with_RegularWeak`, `UndefWeak_with_RegularStrong` and 3 more.
- Assembler directives used as data structures: `.globl`, `.weak`, `.size`, `.weak`, `.size`, `.global`, `.size`, `.weak`, `.size`, `.weak`, `.size`, `.global`.
- FileCheck prefixes encode expected output contracts: `CHECK`, `CHECK-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t
llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/resolution.s -o %t2
ld.lld -discard-all %t %t2 -o %t3
llvm-readelf --symbols %t3 | FileCheck %s
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`.
- target triples/features visible in commands: `x86_64-pc-linux`.
- auxiliary input paths referenced by commands: `%p/Inputs/resolution.s`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- references auxiliary inputs in the command stream: `%p/Inputs/resolution.s`.
- covers target triples: `x86_64-pc-linux`.

## Risks
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readelf`, `FileCheck`
- Lit command count: `4`.
- Check prefixes/signals: `CHECK`, `CHECK-NEXT`
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- sections: `.symtab`.
- symbols/labels: `_start`, `RegularWeak_with_RegularWeak`, `RegularWeak_with_RegularStrong`, `RegularStrong_with_RegularWeak`, `RegularWeak_with_UndefWeak`, `RegularWeak_with_UndefStrong`, `RegularStrong_with_UndefWeak`, `RegularStrong_with_UndefStrong`, `RegularWeak_with_CommonStrong`, `RegularStrong_with_CommonStrong`.
