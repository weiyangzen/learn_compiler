# Research: sources/linux/drivers/virt/coco/Makefile

## Purpose
Maps confidential-computing Kconfig symbols to object directories and core objects. It is the build dispatch table for EFI secrets, Arm pKVM, AMD SEV, Intel TDX, Arm CCA, TSM core, and shared guest TSM code.

## Important APIs/Data Structures
The key build variables are `obj-$(CONFIG_EFI_SECRET)`, `obj-$(CONFIG_ARM_PKVM_GUEST)`, `obj-$(CONFIG_SEV_GUEST)`, `obj-$(CONFIG_INTEL_TDX_GUEST)`, `obj-$(CONFIG_ARM_CCA_GUEST)`, `obj-$(CONFIG_TSM)`, and `obj-$(CONFIG_TSM_GUEST)`.

## Control Flow
Kbuild appends directories or objects according to enabled config symbols. Most entries recurse into a subdirectory; `CONFIG_TSM` directly builds `tsm-core.o`, and `CONFIG_TSM_GUEST` enters the shared `guest/` directory.

## Dependencies
Depends on Kbuild and the corresponding Kconfig symbols. The TDX directory is gated by `CONFIG_INTEL_TDX_GUEST` here, while the TDX guest driver Kconfig symbol in the subdirectory is `TDX_GUEST_DRIVER`.

## Integration Points
Links top-level configuration to the implementation files in this work item. Shared report/measurement code is built through `guest/`, while provider drivers under SEV/TDX/Arm CCA register with those shared interfaces.

## Risks
Symbol mismatch or unmet dependencies can silently skip objects. The top-level TDX recursion is tied to platform capability, while the object inside the subdirectory is tied to `CONFIG_TDX_GUEST_DRIVER`, so both need to line up for a module build.

## Test/Build Signals
Useful signals are `make olddefconfig` and targeted builds for each symbol combination, especially `CONFIG_TSM`, `CONFIG_TSM_GUEST`, `CONFIG_TDX_GUEST_DRIVER`, and `CONFIG_INTEL_TDX_GUEST`.
