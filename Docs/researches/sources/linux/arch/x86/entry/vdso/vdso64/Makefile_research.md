# Research: sources/linux/arch/x86/entry/vdso/vdso64/Makefile

## Purpose
Defines the 64-bit and optional x32 x86 vDSO builds, including object lists, compile mode, x32 object conversion, and linker identities.

## Important APIs/Data Structures
Key declarations are `vdsos-y := 64`, optional `vdsos-$(CONFIG_X86_X32_ABI) += x32`, `vobjs-y := note.o vclock_gettime.o vgetcpu.o vgetrandom.o vgetrandom-chacha.o`, optional `vsgx.o`, `flags-y := -DBUILD_VDSO64 -m64 -mcmodel=small`, the x32 `objcopy -O elf32-x86-64` rule, and `VDSO_LDFLAGS_{64,x32}`.

## Control Flow
Make compiles the common 64-bit objects, optionally converts them into x32-format objects, and then relies on the shared `../common/Makefile.include` rules to link `vdso64.so.dbg` and `vdsox32.so.dbg`. `vsgx.o` is included only when SGX support is enabled.

## Dependencies
Depends on the shared vDSO build include, the wrapper and implementation sources in this directory, and `objcopy` support for `elf32-x86-64` output when x32 is enabled.

## Integration Points
This is the ABI-specific build front-end for the main x86-64 vDSO and the x32 vDSO. It determines whether user space gets fast `getrandom` and SGX enclave-entry helpers in addition to time and getcpu interfaces.

## Risks
The x32 flow is subtle because it compiles 64-bit code first and then rewrites object format. Wrong assumptions here can produce x32 images with incompatible relocations or symbol metadata. Optional SGX inclusion also creates an easy place for ABI drift if linker scripts and object lists diverge.

## Test/Build Signals
Build signals are successful generation of both 64-bit and optional x32 debug images, plus correct `objcopy` conversion of `*-x32.o` files. Runtime signals are working 64-bit/x32 vDSO mappings with the expected exported symbol set, including `getrandom` and SGX when configured.
