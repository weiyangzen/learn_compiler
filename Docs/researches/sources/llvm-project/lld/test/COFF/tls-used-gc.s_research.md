# Research: sources/llvm-project/lld/test/COFF/tls-used-gc.s

## Purpose
`sources/llvm-project/lld/test/COFF/tls-used-gc.s` is a COFF lit regression test for tls, gc behavior on x86_64, coff. It drives tool invocations directly through lit `RUN:` lines and checks the linker or inspection output with FileCheck. The file is intentionally small and uses symbols, sections, relocations, or directives as the observable interface for the surrounding lld test.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `.text@main,"xr",one_only,main`, `.tls$aaa`, `.rdata$_tls_used,"dr",one_only,_tls_used`; exported or referenced symbols include `main`, `tlsvar`, `_tls_used`; notable directives/attributes include `.globl main`, `.globl _tls_used`; relocations named in the file include none visible in this file. The file has 21 source lines and exercises themes: tls, gc.

## Control Flow
 The main lit flow is: 1. `llvm-mc -triple=x86_64-windows-gnu -filetype=obj -o %t.obj %s` 2. `lld-link %t.obj /out:%t.exe /entry:main /subsystem:console /opt:ref` 3. `llvm-readobj --file-headers %t.exe | FileCheck %s` Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
toolchain commands visible in the file: `llvm-mc`, `lld-link`, `opt`, `llvm-readobj`, `FileCheck`; lit gating: REQUIRES: x86; target assumptions: x86_64, coff; FileCheck prefixes: `CHECK`.

## Integration Points
It integrates with the lld lit suite as a self-contained COFF regression test. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
TLS model, section alignment, and relocation relaxation are architecture-sensitive.

## Test/Build Signals
Test/build evidence is carried by 3 `RUN:` command(s), requirements `REQUIRES: x86`, and FileCheck prefixes `CHECK`. The visible tools are `llvm-mc`, `lld-link`, `opt`, `llvm-readobj`, `FileCheck`.
