# Research: sources/llvm-project/lld/test/COFF/wholearchive-implib.s

## Purpose
`sources/llvm-project/lld/test/COFF/wholearchive-implib.s` is a COFF lit regression test for archive, wholearchive behavior on x86_64, coff. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. As LLD usually doesn't use the header/trailer object files from import libraries, but instead synthesizes those structures, we end up with two import directory entries if we force those objects to be included.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include none visible in this file; exported or referenced symbols include `entry`; notable directives/attributes include `.global entry`; relocations named in the file include none visible in this file. The file has 35 source lines and exercises themes: archive, wholearchive.

## Control Flow
 The main lit flow is: 1. `split-file %s %t.dir` 2. `llvm-lib -machine:amd64 -out:%t.lib -def:%t.dir/lib.def` 3. `llvm-mc -filetype=obj -triple=x86_64-windows %t.dir/main.s -o %t.main.obj` 4. `lld-link -out:%t.exe %t.main.obj -wholearchive:%t.lib -entry:entry -subsystem:console` Instruction/control-transfer cues visible in the source include `func`.

## Dependencies
toolchain commands visible in the file: `split-file`, `llvm-mc`, `lld-link`, `llvm-readobj`, `FileCheck`; lit gating: REQUIRES: x86; target assumptions: x86_64, coff; FileCheck prefixes: `CHECK`, `CHECK-NEXT`.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
Test/build evidence is carried by 5 `RUN:` command(s), requirements `REQUIRES: x86`, and FileCheck prefixes `CHECK`, `CHECK-NEXT`. The visible tools are `split-file`, `llvm-mc`, `lld-link`, `llvm-readobj`, `FileCheck`.
