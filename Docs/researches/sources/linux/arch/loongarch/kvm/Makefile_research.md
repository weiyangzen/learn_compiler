# Research: sources/linux/arch/loongarch/kvm/Makefile

## Purpose
This Makefile defines the object composition for the LoongArch KVM backend and ensures the world-switch assembly is always built when the directory is included.

## Important APIs/Data Structures
`obj-$(CONFIG_KVM) += kvm.o` creates the composite KVM object, `obj-y += switch.o` always includes the low-level world-switch code, and the `kvm-y += ...` list enumerates the backend implementation files and interrupt-controller submodules. `CFLAGS_exit.o += $(call cc-disable-warning, override-init)` is the only file-local build tweak.

## Control Flow
At build time the generic `virt/kvm/Makefile.kvm` rules are included first, then this file appends the LoongArch-specific object graph. The final `kvm.o` is a linked aggregate of exit handling, interrupt/timer/MMU/vCPU/VM management, and irqchip emulation.

## Dependencies
This Makefile depends on the generic KVM build framework and on `CONFIG_KVM`. Its object list must stay synchronized with source files that provide required symbols like `kvm_loongarch_init`, `kvm_exc_entry`, and the irqchip registration helpers.

## Integration Points
It is the glue between Kconfig and the actual backend sources. The presence of `switch.o` outside `kvm-y` reflects that the assembly world-switch code is treated specially in the build graph.

## Risks
Omitting an object file here usually becomes a link-time failure, but order and warning flags can also affect subtler behavior. The explicit suppression for `exit.o` suggests that compiler diagnostics in that file are known and intentional.

## Test/Build Signals
The primary signal is successful linkage of `arch/loongarch/kvm/kvm.o`. Missing symbols or duplicated definitions are immediate build failures tied directly to this object list.
