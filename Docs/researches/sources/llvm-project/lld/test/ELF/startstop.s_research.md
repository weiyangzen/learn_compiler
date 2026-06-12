# Research: sources/llvm-project/lld/test/ELF/startstop.s

## Purpose
validates synthesized __start/__stop symbols for sections. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-shared`, `-d`, `--no-show-raw-insn`, `--symbols`, `-r`, `-check-prefix=SYMBOL`.
- Relocation records named in the test: `R_X86_64_RELATIVE`.
- ELF sections inspected or constructed: `.rela.dyn`, `.text`.
- Assembler-defined or checked symbol data includes: `__start_foo`, `__stop_foo`, `__start_bar`, `_start`.
- Assembler directives used as data structures: `.hidden`, `.hidden`, `.hidden`, `.global`, `.section`, `.section`, `.section`, `.quad`, `.quad`, `.section`, `.quad`, `.quad`.
- FileCheck prefixes encode expected output contracts: `DISASM`, `DISASM-EMPTY`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t
ld.lld %t -o %t.so -shared
llvm-objdump -d --no-show-raw-insn %t.so | FileCheck --check-prefix=DISASM %s
llvm-readobj --symbols -r %t.so | FileCheck -check-prefix=SYMBOL %s
```

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`.
- target triples/features visible in commands: `x86_64-unknown-linux`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64-unknown-linux`.
- ties the linker test surface to relocation names consumed by target-specific relocation handling.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-objdump`, `FileCheck`
- Lit command count: `4`.
- Check prefixes/signals: `DISASM`, `DISASM-EMPTY`
- Uses disassembly bytes/instructions as a correctness signal.
- Uses ELF metadata dumps as a correctness signal.

Key tokens watched by the test include:
- relocations: `R_X86_64_RELATIVE`.
- sections: `.rela.dyn`, `.text`.
- symbols/labels: `__start_foo`, `__stop_foo`, `__start_bar`, `_start`.
