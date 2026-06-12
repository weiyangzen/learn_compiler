# Research: sources/linux/arch/arm64/include/asm/hypervisor.h

## Purpose
Collects arm64 hypervisor-service initialization hooks, including Xen inclusion plus KVM and pKVM service setup entry points.

## Important APIs/Data Structures
- Functions and entry points: `pkvm_init_hyp_services`, `kvm_arch_init_hyp_services`, `kvm_init_hyp_services`, `kvm_arm_hyp_service_available`, `kvm_arm_target_impl_cpu_init`.
- Important macros/constants: `_ASM_ARM64_HYPERVISOR_H`.

## Control Flow
Control flow is minimal: `kvm_arch_init_hyp_services()` currently just delegates to `pkvm_init_hyp_services()` when that configuration is active, otherwise the helper is a stub.

## Dependencies
- Direct header dependencies: `<asm/xen/hypervisor.h>`.
- Configuration gates visible in this file: `CONFIG_ARM_PKVM_GUEST`.

## Integration Points
Sits near architecture boot or virtualization setup code that wants a single header for hyp-service initialization.

## Risks
Even small stub wrappers matter because virtualization initialization often depends on configuration-specific weak hooks being wired exactly once.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_ARM_PKVM_GUEST`, so meaningful coverage depends on building the relevant arm64 configurations.
