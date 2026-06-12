# Research: sources/linux/arch/x86/hyperv/Makefile

## Purpose
This Makefile assembles the x86 Hyper-V support objects and the special generated assembly-offset header needed by VTL code.

## Important APIs/Data Structures
- Base objects: `hv_init.o mmu.o nested.o irqdomain.o ivm.o`.
- Conditional objects: `hv_apic.o` on `CONFIG_X86_64`, `hv_spinlock.o` on `CONFIG_PARAVIRT_SPINLOCKS`, `hv_vtl.o mshv_vtl_asm.o` on `CONFIG_HYPERV_VTL_MODE`, and crash support objects on `CONFIG_MSHV_ROOT && CONFIG_CRASH_DUMP`.
- Generated target: `mshv-asm-offsets.h` from `mshv-asm-offsets.s`.

## Control Flow
- Kbuild compiles the always-on Hyper-V support set first.
- If VTL mode is enabled, it ensures `mshv_vtl_asm.o` depends on the generated offsets header.
- Crash trampoline objects remove `-pg` and add `-fno-stack-protector`, matching low-level execution requirements.

## Dependencies
- Relies on standard Kbuild `filechk` processing for offset-header generation.
- Depends on config symbols to include optional APIC, PV spinlock, VTL, and crash pieces.

## Integration Points
- This is the build nexus for the x86 Hyper-V subsystem under `arch/x86/hyperv/`.
- The generated `mshv-asm-offsets.h` is consumed by `mshv_vtl_asm.S`.

## Risks
- The crash trampoline build flags are specialized; removing them could break devirtualization/crash paths.
- Generated-header dependency ordering matters for VTL assembly.

## Test/Build Signals
- Successful builds must produce `mshv-asm-offsets.h` when VTL mode is enabled.
- Config matrix coverage is important because many objects are conditional and have different toolchain constraints.
