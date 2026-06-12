# Research: sources/linux/include/kvm/arm_hypercalls.h

## Purpose
This header declares ARM KVM firmware/hypercall handling for SMCCC calls and firmware register exposure.

## Important APIs/Data Structures
The primary handler is `kvm_smccc_call_handler()`. Inline helpers read SMCCC function and arguments from vCPU registers 0-3 and write return values back to the same registers. Firmware register APIs include init/teardown, register count/index copy, get/set, and VM SMCCC attribute helpers.

## Control Flow
On a trapped SMCCC call, KVM reads the function ID and arguments from guest registers, dispatches in the implementation, and writes up to four return registers. VM initialization/teardown creates per-VM hypercall state, while one-reg and device-attribute operations expose firmware configuration to userspace.

## Dependencies
It depends on ARM KVM emulation helpers for `vcpu_get_reg()` and `vcpu_set_reg()`, user pointer annotations, and KVM device attribute types.

## Integration Points
This is used by the ARM KVM trap path, PSCI/firmware emulation, userspace migration register enumeration, and VM-level SMCCC feature configuration.

## Risks
Register-number assumptions are ABI-sensitive. Wrong return register ordering or missing userspace-visible firmware state breaks guest firmware probes and migration.

## Test/Build Signals
KVM selftests and guest boot tests should verify SMCCC calls, firmware one-reg enumeration, and VM SMCCC attribute behavior.
