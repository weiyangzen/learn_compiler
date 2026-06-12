# Research: sources/llvm-project/lld/test/ELF/sectionstart.s

## Purpose
validates --section-start placement behavior. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-pc-linux`, `--section-start`, `--section-start=.data=0x110000`, `--noinhibit-exec`, `--section-headers`, `-pie`, `--image-base=0x90000`, `-Ttext=0x100000`, `-Tdata=0x110000`, `-Tbss=0x200000`, `-Ttext=100000` and 13 more.
- ELF sections inspected or constructed: `.text`, `.data`, `.bss`.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.globl`, `.long`, `.zero`.
- FileCheck prefixes encode expected output contracts: `LINK`, `CHECK`, `CHECK-NEXT`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o
not ld.lld %t.o --section-start .text=0x100000 \
  --section-start=.data=0x110000 --section-start .bss=0x200000
ld.lld %t.o --section-start .text=0x100000 \
  --section-start=.data=0x110000 --section-start .bss=0x200000 --noinhibit-exec -o %t 2>&1 | \
  FileCheck %s --check-prefix=LINK --implicit-check-not=warning:
llvm-objdump --section-headers %t | FileCheck %s
ld.lld %t.o -pie --section-start .text=0x100000 \
  --section-start=.data=0x110000 --section-start .bss=0x200000 -o %t 2>&1 | count 0
llvm-objdump --section-headers %t | FileCheck %s
```
Additional `RUN:` lines not repeated here: 19.

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`.
- target triples/features visible in commands: `x86_64-pc-linux`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64-pc-linux`.

## Risks
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`
- Lit command count: `29`.
- Check prefixes/signals: `LINK`, `CHECK`, `CHECK-NEXT`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- sections: `.text`, `.data`, `.bss`.
- symbols/labels: `_start`.
