# Research: sources/llvm-project/lld/test/ELF/aarch64-cortex-a53-843419-thunk-range.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-cortex-a53-843419-thunk-range.s` is a ELF lit regression test for got, pac, cortex-a53-843419, R_AARCH64_JUMP26 behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. / %t2 is more than 128MiB. Delete it early. / We use %(\parameter) to evaluate expression, which requires .altmacro. / Test to reproduce the conditions that trigger R_AARCH64_JUMP26 out of range

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text.01, "ax", %progbits`, `.text.02, "ax", %progbits`, `.text.03, "ax", %progbits`, `.text.04, "ax", %progbits`, `.target, "ax", %progbits`, `.data`; exported or referenced symbols include `_start`, `func`, `space1`, `space2`, `far\from`, `dat1`; notable directives/attributes include `.globl _start`, `.type _start, %function`, `.global func`, `.type func, %function`, `.global space1`, `.global space2`, `.global far\from`, `.type far\from, %function`, `.global dat1`; relocations named in the file include `R_AARCH64_JUMP26`. The file has 98 source lines and exercises themes: got, pac, cortex-a53-843419, R_AARCH64_JUMP26.

## Control Flow
 The main lit flow is: 1. `split-file %s %t` 2. `llvm-mc -filetype=obj -triple=aarch64 --asm-macro-max-nesting-depth=40000 %t/asm -o %t.o` 3. `ld.lld -T %t/lds -fix-cortex-a53-843419 %t.o -o %t2 --print-map 2>&1 | FileCheck %s` 4. `rm %t.o %t2` Instruction/control-transfer cues visible in the source include `x0`, `x1`, `far\from`.

## Dependencies
toolchain commands visible in the file: `split-file`, `llvm-mc`, `ld.lld`, `FileCheck`, `rm`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks. Explicit relocation names anchor target-specific linker behavior.

## Risks
erratum-fix tests depend on exact instruction alignment and synthetic thunk placement; processor feature notes and landing-pad instructions must stay synchronized; relocation encodings, addends, and overflow ranges are the primary regression surface.

## Test/Build Signals
Test/build evidence is carried by 4 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`. The visible tools are `split-file`, `llvm-mc`, `ld.lld`, `FileCheck`, `rm`.
