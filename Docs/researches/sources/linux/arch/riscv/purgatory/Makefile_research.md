# Research: sources/linux/arch/riscv/purgatory/Makefile

## Purpose
This Makefile builds the standalone RISC-V kexec purgatory image and then wraps it into a normal kernel object so the main kernel can embed it.

## Important APIs/Data Structures
The important build products are `purgatory.ro`, `purgatory.chk`, and `kexec-purgatory.o`. `purgatory-y` defines the object list, including local files plus reused generic/lib sources such as `sha256.o`, `string.o`, `memcpy.o`, and `memset.o`. `PURGATORY_CFLAGS` and `PURGATORY_CFLAGS_REMOVE` describe the freestanding build environment.

## Control Flow
The Makefile compiles the purgatory objects with freestanding, medany, no-stack-protector flags and strips out profiling, tracing, CFI, SCS, PIE, and kernel-model settings that do not work for the standalone image. It links `purgatory.ro` with `-r`, links `purgatory.chk` without `-r` to force unresolved-symbol checks, and only then allows `kexec-purgatory.o` to be generated from the resulting binary blob.

## Dependencies
It depends on architecture string/memory assembly helpers, generic lib sources, and numerous top-level kernel build flags. Several sections explicitly respond to configuration such as `CONFIG_KASAN_GENERIC`, `CONFIG_FUNCTION_TRACER`, `CONFIG_STACKPROTECTOR*`, `CONFIG_CFI`, `CONFIG_RELOCATABLE`, and `CONFIG_SHADOW_CALL_STACK`.

## Integration Points
This file connects the RISC-V purgatory runtime to kexec by producing the embedded `kexec-purgatory.o` payload consumed elsewhere in the architecture kexec flow.

## Risks
The main risk is accidentally inheriting normal kernel instrumentation or relocation behavior into the standalone purgatory environment. The explicit compile/link flag filtering shows that unresolved symbols, profiling sections, overlapping text sections, or incompatible code models would break kexec handoff.

## Test/Build Signals
`purgatory.chk` is an explicit build-time validation signal for unresolved symbols. Successful production of `kexec-purgatory.o` and absence of link failures are the main indicators.
