# Research: sources/linux/include/kvm/arm_psci.h

## Purpose
This header defines ARM KVM PSCI version constants and the PSCI call entry point used for guest CPU/power-management firmware emulation.

## Important APIs/Data Structures
It maps PSCI versions 0.1 through 1.3, defines `KVM_ARM_PSCI_LATEST`, provides `kvm_psci_version()`, and declares `kvm_psci_call()`.

## Control Flow
`kvm_psci_version()` returns PSCI 0.1 unless the vCPU feature indicates PSCI 0.2-or-newer support. For newer guests it prefers a userspace-selected VM version and otherwise returns the latest supported version. `kvm_psci_call()` handles trapped guest PSCI invocations.

## Dependencies
It depends on `linux/kvm_host.h`, UAPI PSCI constants, vCPU feature checks, and VM architecture PSCI state.

## Integration Points
The trapped firmware-call path calls into PSCI handling. Userspace configures PSCI exposure through vCPU/VM feature state used by this header.

## Risks
Changing the default latest version affects guest-visible firmware ABI. Userspace-selected versions must be honored for migration compatibility.

## Test/Build Signals
Guest boot, CPU on/off, reset/shutdown, PSCI FEATURES, and migration tests are the main runtime signals.
