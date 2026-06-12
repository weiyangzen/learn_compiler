# Research: sources/linux/arch/powerpc/include/asm/book3s/64/hash-pkey.h

## Purpose
Implements hash-MMU-specific translation between Linux VM/PTE protection-key bits and hardware HPTE key fields. It also defines the default kernel key used when KUAP/KUEP need protected kernel mappings.

## Important APIs/Data Structures
Key APIs are `HASH_DEFAULT_KERNEL_KEY`, `hash__vmflag_to_pte_pkey_bits()`, `pte_to_hpte_pkey_bits()`, and `hash__pte_to_pkey_bits()`. The functions translate between `VM_PKEY_BIT*`, `H_PTE_PKEY_BIT*`, and `HPTE_R_KEY_BIT*` domains.

## Control Flow
Runtime translation is simple bit mapping, but `pte_to_hpte_pkey_bits()` adds policy: when KUAP/KUEP features are active and the PTE encodes key 0, callers can request substitution of the default kernel key via `HPTE_USE_KERNEL_KEY`.

## Dependencies
Depends on hash-mode PTE key bit definitions, MMU feature detection for KUAP/KUEP, and the VM flag definitions supplied by generic MM headers.

## Integration Points
Consumed by the broader pkeys interface in `book3s/64/pkeys.h` and by hash-mode HPTE insertion/update paths that need hardware key encodings.

## Risks
Protection-key translation bugs can invert access permissions or defeat KUAP/KUEP assumptions. The special-case kernel-key substitution is subtle because it depends on both feature bits and caller flags.

## Test/Build Signals
Build signal is successful compilation when pkey and hash-mode headers are combined. Runtime signals are correct mprotect/pkey behavior and expected kernel/user access restrictions on hash-mode systems with pkeys enabled.
