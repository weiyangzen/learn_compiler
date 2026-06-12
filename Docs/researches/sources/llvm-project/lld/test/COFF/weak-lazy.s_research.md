# Research: sources/llvm-project/lld/test/COFF/weak-lazy.s

## Purpose
`sources/llvm-project/lld/test/COFF/weak-lazy.s` is a COFF lit regression test for weak behavior on coff, i386. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. -export:func creates a weak alias to a lazy symbol. Make sure we can handle that when processing -export:func2=func.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text`; exported or referenced symbols include `0;`, `@feat.00`, `_func@0`; notable directives/attributes include `.type 0;`, `.globl @feat.00`, `.set @feat.00, 1`, `.globl _func@0`; relocations named in the file include none visible in this file. The file has 18 source lines and exercises themes: weak.

## Control Flow
 The main lit flow is: 1. `llvm-mc -filetype=obj -triple=i686-windows %s -o %t.obj` 2. `llvm-lib -machine:x86 -out:%t-func.lib %t.obj` 3. `lld-link -dll -noentry -machine:x86 -out:%t.dll %t-func.lib -export:func -export:func2=func` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `lld-link`; lit gating: REQUIRES: x86; target assumptions: coff, i386.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
Test/build evidence is carried by 3 `RUN:` command(s), requirements `REQUIRES: x86`, and FileCheck prefixes none visible in this file. The visible tools are `llvm-mc`, `lld-link`.
