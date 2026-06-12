# Research: sources/linux/arch/arm64/kvm/Kconfig

## Purpose
- Defines arm64 KVM configuration options, dependencies, and developer/debug features.

## Important APIs/Data Structures
- `menuconfig KVM` selects the base virtualization feature set and a large collection of generic KVM capabilities.
- `PTDUMP_STAGE2_DEBUGFS`, `NVHE_EL2_DEBUG`, `NVHE_EL2_TRACING`, `PKVM_DISABLE_STAGE2_ON_PANIC`, and `PKVM_STACKTRACE` are the arm64-specific options in this file.

## Control Flow
- Kconfig control flow is declarative: enabling `VIRTUALIZATION` exposes `KVM`, which then conditionally exposes debug and protected-KVM-related options.
- `NVHE_EL2_TRACING` and `PKVM_STACKTRACE` are only reachable through the appropriate debug/protected KVM settings.

## Dependencies
- Depends on generic virtualization/KVM Kconfig, tracing, debugfs, ptdump support, and protected nVHE/pKVM assumptions.

## Integration Points
- Drives which source files and linker/layout features are built, especially around nVHE EL2 tracing and protected KVM debugging behavior.
- Several options map directly onto code paths referenced by the arm64 kernel linker script and KVM Makefile.

## Risks
- Some options intentionally weaken security or crash isolation for debugging, especially `PKVM_DISABLE_STAGE2_ON_PANIC`.
- Nested option structure means support expectations can be confusing if users enable KVM without understanding VHE/nVHE/pKVM distinctions.

## Test/Build Signals
- The selected generic KVM symbols show the breadth of arm64 KVM feature integration.
- Help text clearly labels which options are for local hypervisor development vs production use.
