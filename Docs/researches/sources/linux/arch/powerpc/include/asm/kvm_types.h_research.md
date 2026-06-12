# Research: sources/linux/arch/powerpc/include/asm/kvm_types.h

## Purpose
Defines the `KVM_SUB_MODULES` string used to describe which PowerPC KVM submodules exist as loadable modules. It is a tiny build-time coordination header rather than a runtime interface.

## Important APIs/Data Structures
The only real API is the `KVM_SUB_MODULES` macro, which is conditionally set to `kvm-pr`, `kvm-hv`, or `kvm-pr,kvm-hv` depending on whether the corresponding Book3S 64-bit KVM implementations are built as modules.

## Control Flow
Control flow is entirely preprocessor-driven. The build selects one of four outcomes: both submodules, PR only, HV only, or no `KVM_SUB_MODULES` definition at all.

## Dependencies
Dependencies are the Kconfig symbols `CONFIG_KVM_BOOK3S_64_PR` and `CONFIG_KVM_BOOK3S_64_HV`, interpreted through `IS_MODULE()`. There are no runtime code dependencies.

## Integration Points
Its integration point is module metadata and any infrastructure that needs to know which architecture-specific KVM modules should be considered companions.

## Risks
Risk is low, but the macro is easy to overlook when changing module names or splitting KVM implementations. A stale string would not necessarily break compilation, but it could confuse module-loading or packaging logic.

## Test/Build Signals
Build signals are enough here: inspect generated preprocessing for the three module combinations and the built-in case. No direct runtime testing is required beyond verifying module discovery/loading behavior in modular builds.
