# Research: sources/linux/arch/x86/include/asm/mman.h

## Purpose
Adds x86-specific mmap protection-bit handling on top of the UAPI memory-management definitions, specifically for Intel protection keys.

## Important APIs/Data Structures
- `arch_calc_vm_prot_bits(prot, key)` maps a protection-key number onto the four `VM_PKEY_BIT*` VMA flag bits when pkeys are enabled.
- The rest of the visible interface comes from the included `uapi/asm/mman.h`.

## Control Flow
- The only x86-specific behavior is a preprocessor macro enabled by `CONFIG_X86_INTEL_MEMORY_PROTECTION_KEYS`.

## Dependencies
- Depends on the pkey-related `VM_PKEY_BIT*` definitions being visible through the surrounding MM headers and on the UAPI include.

## Integration Points
- Used by mmap/mprotect code when translating user pkey selections into VMA metadata on x86.

## Risks
- Incorrect bit packing here would break the kernel's VMA-to-PKRU policy mapping for every pkey-enabled process.

## Test/Build Signals
- The main build signal is `CONFIG_X86_INTEL_MEMORY_PROTECTION_KEYS`.
- Because the file mostly re-exports UAPI definitions, mm protection-key tests are the practical validation path.
