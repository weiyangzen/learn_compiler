# Research: sources/linux/arch/loongarch/kvm/Kconfig

## Purpose
This Kconfig file exposes LoongArch KVM support to kernel configuration and states the architectural prerequisites and selected core KVM facilities.

## Important APIs/Data Structures
The main symbols are `VIRTUALIZATION` and `KVM`. `KVM` depends on `AS_HAS_LVZ_EXTENSION && 64BIT` and selects common KVM subsystems such as IRQ routing, IRQ chips, MMIO, dirty logging support, guest-work transfer, and optional guest perf events.

## Control Flow
Configuration flow is simple: `VIRTUALIZATION` gates the submenu, and enabling `KVM` pulls in the rest of the LoongArch backend through build rules in the local Makefile and generic KVM infrastructure.

## Dependencies
It depends on assembler support for the LVZ extension and on a 64-bit LoongArch kernel build. The select list ties this backend to generic KVM facilities rather than reimplementing them locally.

## Integration Points
This symbol is the entry point that decides whether the files in `arch/loongarch/kvm/` are built at all. It also controls feature availability exposed to userspace through the rest of the backend.

## Risks
Changing dependency or select lines can silently produce unsupported build combinations. The `select` list is part of the backend contract; removing one can lead to compile or runtime failures far away from this file.

## Test/Build Signals
The build signal is whether `CONFIG_KVM` appears and successfully compiles the LoongArch KVM objects. Menu visibility and dependency enforcement are the configuration-time validation points.
