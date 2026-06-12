# Research: sources/llvm-project/lld/test/COFF/tls_suffix_sorting.s

## Purpose
`sources/llvm-project/lld/test/COFF/tls_suffix_sorting.s` is a COFF lit regression test for tls behavior on x86_64, coff. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. Check that .tls$$foo is sorted after the start marker (aa) and before the end marker (ff).

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text`, `.tls$$foo,"dw"`; exported or referenced symbols include `main`, `foo`; notable directives/attributes include `.globl main`; relocations named in the file include none visible in this file. The file has 27 source lines and exercises themes: tls.

## Control Flow
 The main lit flow is: 1. `llvm-mc -triple=x86_64-windows-gnu %S/Inputs/tlssup.s -filetype=obj -o %t.tlssup.o` 2. `llvm-mc -triple=x86_64-windows-gnu %s -filetype=obj -o %t.main.o` 3. `lld-link -lldmingw -entry:main %t.main.o %t.tlssup.o -out:%t.exe` 4. `llvm-objdump -s %t.exe | FileCheck %s` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `lld-link`, `llvm-objdump`, `FileCheck`; lit gating: REQUIRES: x86; target assumptions: x86_64, coff; FileCheck prefixes: `CHECK`.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
TLS model, section alignment, and relocation relaxation are architecture-sensitive.

## Test/Build Signals
Test/build evidence is carried by 4 `RUN:` command(s), requirements `REQUIRES: x86`, and FileCheck prefixes `CHECK`. The visible tools are `llvm-mc`, `lld-link`, `llvm-objdump`, `FileCheck`.
