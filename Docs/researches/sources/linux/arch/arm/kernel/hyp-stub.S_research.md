# Research: sources/linux/arch/arm/kernel/hyp-stub.S

## Purpose
Installs and implements the minimal ARM virtualization-mode hypervisor stub used during early boot and soft-restart handling on systems that boot in Hyp mode.

## Important APIs/Data Structures
Exports `__boot_cpu_mode`, `__hyp_stub_install`, `__hyp_stub_install_secondary`, `__hyp_set_vectors`, `__hyp_soft_restart`, and `__hyp_stub_vectors`. Uses hypervisor control registers such as HVBAR/HCR/HCPTR/HSTR/HSCTLR, and HVC request IDs like `HVC_SET_VECTORS` and `HVC_SOFT_RESTART`.

## Control Flow
The primary installation path records boot mode; secondary installation verifies that all CPUs booted consistently and only proceeds if they arrived in Hyp mode. It then installs the vector base, disables traps, configures HSCTLR/HDCR, mirrors MIDR/MPIDR into virtualized registers, optionally exposes arch timer and GICv3 system registers, and returns. Trap handling only supports vector changes for zImage and soft restart; unknown calls return `HVC_STUB_ERR`.

## Dependencies
Depends on ARM virtualization extensions, optional arch timer and GICv3 support, and early boot conditions where MMU and D-cache are off.

## Integration Points
Called from `head.S` during early boot. It preserves enough Hyp setup that the rest of the kernel can run in SVC mode while still issuing controlled HVC calls for restart/vector handoff.

## Risks
The file touches privileged virtualization registers very early. Firmware inconsistencies between CPUs are explicitly detected because partial installation would be unsafe.

## Test/Build Signals
Boot-mode mismatch is stored in `__boot_cpu_mode` and prevents further installation. Successful boots and soft restarts on Hyp-booted systems are the main runtime signals.
