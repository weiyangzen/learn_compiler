# Research: sources/llvm-project/lld/test/ELF/aarch64-feature-bti-plt.s

## Purpose
`sources/llvm-project/lld/test/ELF/aarch64-feature-bti-plt.s` is a ELF lit regression test for plt, bti behavior on aarch64, elf. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. CHECK-NEXT: bti c # foo@plt is targeted by a range extension thunk with an indirect branch. # Add a bti c instruction.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text.near 0x1000 : AT(0x1000) { *(.text.near) }`, `.text.far 0xf0000000 : AT(0xf0000000) { *(.text.far) }`, `.text.near, "ax", %progbits`, `.text.far, "ax", %progbits`; exported or referenced symbols include `foo`, `biz`, `bar`, `func`; notable directives/attributes include `.global foo`, `.global biz`, `.type bar, %function`, `.type func, %function`; relocations named in the file include none visible in this file. The file has 54 source lines and exercises themes: plt, bti.

## Control Flow
 The main lit flow is: 1. `rm -rf %t && split-file %s %t` 2. `llvm-mc --triple=aarch64 --filetype=obj -o %t.o %t/a.s` 3. `ld.lld --shared -T %t/largegap.lds -z force-bti %t.o -o %t.elf` 4. `llvm-objdump -d %t.elf | FileCheck %s` Instruction/control-transfer cues visible in the source include `x16`, `{{.*}}`, `foo`, `biz`.

## Dependencies
toolchain commands visible in the file: `split-file`, `rm`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`; lit gating: REQUIRES: aarch64; target assumptions: aarch64, elf; FileCheck prefixes: `CHECK`, `CHECK-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained ELF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
processor feature notes and landing-pad instructions must stay synchronized.

## Test/Build Signals
Test/build evidence is carried by 4 `RUN:` command(s), requirements `REQUIRES: aarch64`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`. The visible tools are `split-file`, `rm`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
