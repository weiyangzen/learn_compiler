# Research: sources/linux/arch/arm64/kvm/hyp/vhe/Makefile

## Purpose
This Makefile defines the object composition and compile-time flags for the ARM64 KVM VHE hypervisor-side code.

## Important APIs/Data Structures
- `asflags-y := -D__KVM_VHE_HYPERVISOR__`
- `ccflags-y := -D__KVM_VHE_HYPERVISOR__`
- `CFLAGS_switch.o += -Wno-override-init`
- `obj-y := ...`

## Control Flow
- The file has no runtime control flow; its role is build orchestration.
- It globally defines `__KVM_VHE_HYPERVISOR__` for both assembler and C compilation in this directory.
- It suppresses `-Woverride-init` specifically for `switch.o`.
- It assembles the VHE object list from local VHE files plus shared hyp objects from the parent directory.

## Dependencies
- Local VHE objects: `timer-sr.o`, `sysreg-sr.o`, `debug-sr.o`, `switch.o`, `tlb.o`.
- Shared hyp objects: `vgic-v3-sr.o`, `aarch32.o`, `vgic-v2-cpuif-proxy.o`, `entry.o`, `fpsimd.o`, `hyp-entry.o`, `exception.o`, `vgic-v5-sr.o`.

## Integration Points
- This file is the build-time integration hub tying together the VHE switch path, sysreg handling, TLB maintenance, and virtual GIC support.
- The macro definition likely selects VHE-specific code paths in included headers and shared source files.

## Risks
- The custom warning suppression on `switch.o` indicates that file intentionally uses initializer patterns that would otherwise warn; removing it could break clean builds.
- Any missing object here would manifest as unresolved functionality at link time rather than a localized compile error.

## Test/Build Signals
- The file itself is a build signal: successful VHE linkage depends on this object list being complete.
- `__KVM_VHE_HYPERVISOR__` is the key compile-time signal consumed by downstream code.
