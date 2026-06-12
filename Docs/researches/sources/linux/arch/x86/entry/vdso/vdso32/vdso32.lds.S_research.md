# Research: sources/linux/arch/x86/entry/vdso/vdso32/vdso32.lds.S

## Purpose
Defines the 32-bit x86 vDSO linker/version script, layering i386-specific exported symbols and entrypoint policy on top of the shared x86 vDSO layout.

## Important APIs/Data Structures
The script sets `BUILD_VDSO32`, includes `common/vdso-layout.lds.S`, declares `ENTRY(__kernel_vsyscall)`, and defines two symbol versions: `LINUX_2.6` for time/getcpu exports and `LINUX_2.5` for legacy syscall and sigreturn trampolines.

## Control Flow
At link time the script first imports the common section/PHDR layout, then sets the ELF entry point used for `AT_SYSINFO`, and finally restricts which symbols are globally visible from the finished shared object.

## Dependencies
Depends on `asm/page.h` and the common linker script. The exported symbol names must match objects provided by `system_call.S`, `sigreturn.S`, and the shared time/getcpu wrappers.

## Integration Points
This file is the 32-bit vDSO ABI contract seen by libc and debuggers. It connects the shared layout to the i386 symbol surface and the `linux-gate.so.1` style entry semantics.

## Risks
Version-script mistakes can silently hide required symbols or export the wrong ones, breaking old user space that expects both the historical trampoline names and modern `__vdso_*` time interfaces. The `ENTRY(__kernel_vsyscall)` choice is also ABI-visible.

## Test/Build Signals
Build signals are successful vDSO linking with the expected global symbols under `readelf --dyn-syms`. Runtime signals are that 32-bit processes receive both the legacy syscall/sigreturn symbols and the newer `__vdso_*` functions with the right version tags.
