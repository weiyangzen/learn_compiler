# Research: sources/linux/arch/x86/include/asm/kvm_types.h

## Purpose
Supplies small x86 KVM build-time type and module-selection helpers. Its main job is to describe which vendor KVM submodules exist and to expose a cache sizing constant for x86 KVM memory caches.

## Important APIs/Data Structures
- `KVM_SUB_MODULES` expands to `kvm-amd`, `kvm-intel`, or both depending on which vendor modules are configured as modules.
- `EXPORT_SYMBOL_FOR_KVM(symbol)` is undefined when there is no vendor module to consume `kvm.ko` exports.
- `KVM_ARCH_NR_OBJS_PER_MEMORY_CACHE` fixes the x86 cache-object batch size at 40.

## Control Flow
- All behavior is preprocessor-driven. The header selects the vendor module list from `CONFIG_KVM_AMD` and `CONFIG_KVM_INTEL` states.
- If neither vendor backend is built as a module, the file deliberately suppresses KVM-specific symbol export decoration.

## Dependencies
- Relies entirely on Kconfig state and generic module macros; it has no runtime dependencies.

## Integration Points
- Feeds build and export logic for `kvm.ko` and the vendor backend modules.
- The memory-cache constant is consumed by x86 KVM MMU allocation code.

## Risks
- This file looks small, but getting the vendor-module cases wrong can lead to unresolved exports or incorrectly packaged module dependencies.
- The cache sizing constant is effectively part of x86 KVM tuning; changing it can alter allocator behavior across the MMU code.

## Test/Build Signals
- Primary build signals are `IS_MODULE(CONFIG_KVM_AMD)` and `IS_MODULE(CONFIG_KVM_INTEL)`.
- The absence of runtime code means validation is mostly through successful KVM module builds and correct symbol export resolution.
