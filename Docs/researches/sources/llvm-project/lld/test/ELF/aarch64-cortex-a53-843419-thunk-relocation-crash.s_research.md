# Research: sources/llvm-project/lld/test/ELF/aarch64-cortex-a53-843419-thunk-relocation-crash.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-cortex-a53-843419-thunk-relocation-crash.s` is a ELF lit regression test for relocation, reloc, got, bti behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. / Test case for specific crash wrt interaction between thunks and errata / patches where the size of the added thunks meant that a range-extension / thunk to the patch was required. We need to check that a BTI Thunk is

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.note.gnu.property,"a"`, `.text.01, "ax", %progbits`, `.text.far, "ax", %progbits`, `.data`, `.text 0x10000 : {`; exported or referenced symbols include `_start`, `far_away_no_bti`, `far_away`, `dat`; notable directives/attributes include `.globl _start`, `.type _start, %function`, `.globl far_away_no_bti`, `.type far_away, function`, `.globl dat`, `.note.gnu.property`, `.section .note.gnu.property`; relocations named in the file include none visible in this file. The file has 107 source lines and exercises themes: relocation, reloc, got, bti, pac, cortex-a53-843419.

## Control Flow
 The main lit flow is: 1. `rm -rf %t && split-file %s %t && cd %t` 2. `llvm-mc -mattr=+bti -filetype=obj -triple=aarch64 asm -o a.o` 3. `ld.lld --script lds -fix-cortex-a53-843419 -verbose a.o -o exe \` 4. `2>&1 | FileCheck -check-prefix=CHECK-PRINT %s` Instruction/control-transfer cues visible in the source include `far_away_no_bti`, `x0`, `x1`, `0x10008`, `x16`, `0x8010038`, `0x8011028`, `0x8010020`, `0x10011040`, `0x1001102c`.

## Dependencies
toolchain commands visible in the file: `split-file`, `rm`, `cd`, `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-objdump`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK-PRINT`, `CHECK`, `CHECK-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
erratum-fix tests depend on exact instruction alignment and synthetic thunk placement; processor feature notes and landing-pad instructions must stay synchronized; relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
Test/build evidence is carried by 5 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK-PRINT`, `CHECK`, `CHECK-NEXT`. The visible tools are `split-file`, `rm`, `cd`, `llvm-mc`, `ld.lld`, `FileCheck`, `llvm-objdump`.
