# Research: sources/linux/arch/x86/entry/vdso/vdso32/Makefile

## Purpose
Defines how the 32-bit x86 vDSO image is built, including its object list, compilation mode, fake 32-bit configuration shim for 64-bit kernels, and linker identity.

## Important APIs/Data Structures
The main build declarations are `vdsos-y := 32`, `vobjs-y := note.o vclock_gettime.o vgetcpu.o system_call.o sigreturn.o`, `flags-y := -DBUILD_VDSO32 -m32 -mregparm=0`, optional inclusion of `fake_32bit_build.h`, and `VDSO_LDFLAGS_32 := -m elf_i386 -soname linux-gate.so.1`.

## Control Flow
Kbuild compiles the listed objects as 32-bit code, optionally injects the fake 32-bit configuration header when building from an x86-64 kernel tree, then includes the shared `../common/Makefile.include` logic to link and embed the final image.

## Dependencies
Depends on the shared vDSO build rules in `common/Makefile.include`, the thin wrapper sources in this directory, and the optional configuration shim in `fake_32bit_build.h`. Its outputs are later mapped by `vma.c`.

## Integration Points
This file is the ABI-specific build entry for the i386/compat vDSO. It determines which syscall trampoline, sigreturn entrypoints, and time/getcpu wrappers are present in the final `linux-gate.so.1` image.

## Risks
Cross-compiling 32-bit code inside a 64-bit kernel tree is delicate, so the fake config include and `-m32` flag policy are important. Wrong object lists or flags here can yield a malformed vDSO that still links but exposes the wrong ABI or calling convention.

## Test/Build Signals
Build signals are successful generation of `vdso32.so.dbg` and its embedded image, with checker flags correctly forced to 32-bit mode. Runtime signals are that 32-bit processes receive a functional `linux-gate.so.1` with working `__kernel_vsyscall`, signal-return stubs, and time/getcpu entrypoints.
