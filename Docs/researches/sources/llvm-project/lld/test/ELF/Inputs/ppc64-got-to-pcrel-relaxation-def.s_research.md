# Research: sources/llvm-project/lld/test/ELF/Inputs/ppc64-got-to-pcrel-relaxation-def.s

## Purpose
`sources/llvm-project/lld/test/ELF/Inputs/ppc64-got-to-pcrel-relaxation-def.s` is a ELF auxiliary input object source for got behavior on ppc64, elf. It is expected to be assembled or compiled by another test rather than to run as a complete lit test on its own. The file is intentionally small and uses symbols, sections, relocations, or directives as the observable interface for the surrounding lld test.

## Important APIs/Data Structures
The important data structures are assembler-level sections, symbols, relocation expressions, and target attributes. Sections include `".text"`, `".data"`; exported or referenced symbols include `storeVal_vector`, `useVal_vector`, `storeVal_longlong`, `useAddr_sshort`, `storeVal_double`, `useAddr_float`, `useVal_uint`, `storeVal`, `useAddr_longlong`, `useVal_longlong`, `storeVal_sshort`, `useVal_sshort`, `storeVal_sint`, `useAddr_sint`; notable directives/attributes include `.comm storeVal_vector,8,8`, `.comm useVal_vector,8,8`, `.globl storeVal_longlong, useAddr_longlong, useVal_longlong, storeVal_sshort`, `.globl useAddr_sshort, useVal_sshort, storeVal_sint, useAddr_sint, useVal_sint`, `.globl storeVal_double, useAddr_double, useVal_double, storeVal_float`, `.globl useAddr_float, useVal_float, storeVal_uint, storeVal_uint`, `.globl useVal_uint, storeVal_ushort, useAddr_ushort, useVal_ushort`, `.globl storeVal, useAddr, useVal`, `.type storeVal_longlong, @object`; relocations named in the file include none visible in this file. The file has 66 source lines and exercises themes: got.

## Control Flow
 As an input fixture, control flow is encoded in the symbol bodies and relocation sites rather than in local `RUN:` commands. Defined labels/directives such as `storeVal_vector`, `useVal_vector`, `storeVal_longlong`, `useAddr_sshort`, `storeVal_double`, `useAddr_float`, `useVal_uint`, `storeVal`, `useAddr_longlong`, `useVal_longlong`, `storeVal_sshort`, `useVal_sshort`, `storeVal_sint`, `useAddr_sint` are consumed by parent tests. Instruction/control-transfer cues visible in the source include none visible in this file.

## Dependencies
target assumptions: ppc64, elf.

## Integration Points
It integrates with a sibling or parent ELF test by providing a reusable object fixture under `test/ELF/Inputs/`. Section layout and names are part of the contract because linker scripts, garbage collection, relaxation, or dump checks can match them. Symbol names are externally visible test hooks for resolution, relocation, wrapping, archive extraction, or diagnostic checks.

## Risks
the fixture is compact, so removing a label, directive, or section can silently invalidate a parent test assumption.

## Test/Build Signals
This input has no local `RUN:` commands; its build signal is that it remains valid assembly source for the target context `ppc64, elf` and provides the expected sections/symbols to consuming tests. FileCheck prefixes in this file are none visible in this file.
