# Research: sources/linux/drivers/firmware/smccc/Makefile

## Purpose
This Makefile maps Arm SMCCC discovery Kconfig symbols to implementation objects.

## Important APIs/Data Structures
`smccc.o` and `kvm_guest.o` are built when `CONFIG_HAVE_ARM_SMCCC_DISCOVERY` is enabled. `soc_id.o` is built when `CONFIG_ARM_SMCCC_SOC_ID` is enabled.

## Control Flow
There is no runtime control flow in the Makefile. Kbuild uses these object lists to include common SMCCC state management, KVM guest hypervisor-service discovery, and optional SoC ID registration.

## Dependencies
The Makefile depends on symbols from `smccc/Kconfig` and Kbuild object rules. `soc_id.o` assumes the common SMCCC helpers are available through the discovery symbol dependency.

## Integration Points
This file ensures PSCI-triggered SMCCC discovery support and KVM service tracking are linked together. Optional SoC ID registration is split so systems can compile discovery without SoC bus exposure if configured that way.

## Risks
Because `kvm_guest.o` is linked with generic SMCCC discovery, compile issues in KVM discovery affect all `HAVE_ARM_SMCCC_DISCOVERY` builds. The object split is otherwise simple and has low build-system risk.

## Test/Build Signals
Build output should include `smccc.o kvm_guest.o` with discovery and add `soc_id.o` with SoC ID support. Link errors usually indicate missing exported declarations in Arm SMCCC or architecture headers.
