# Research: sources/linux/arch/powerpc/include/asm/book3s/64/pkeys.h

## Purpose
Provides the PPC64 Book3S public pkey translation helpers above the hash-specific implementation. It enforces current mode assumptions while presenting architecture-generic helper names.

## Important APIs/Data Structures
The two key APIs are `vmflag_to_pte_pkey_bits(vm_flags_t)` and `pte_to_pkey_bits(u64)`. Both delegate to hash-mode helpers after checking MMU capabilities and mode, and they `BUG()` if called while radix is enabled in this subset.

## Control Flow
At runtime `vmflag_to_pte_pkey_bits()` first short-circuits to zero if the CPU lacks pkey support, then enforces hash-mode-only semantics before delegating. `pte_to_pkey_bits()` similarly rejects radix and translates hash PTE bits into a small key number.

## Dependencies
Depends on `hash-pkey.h`, `mmu_has_feature(MMU_FTR_PKEY)`, and `radix_enabled()`. It assumes the current pkey implementation lives entirely in hash mode for the code shown here.

## Integration Points
Used by higher-level PPC64 memory-protection code that wants architecture-level pkey helpers without binding directly to hash translation details.

## Risks
The hard `BUG()`s mean mode misuse is fatal. If radix pkey support evolves elsewhere, this wrapper must track it or it becomes a trap for legitimate callers.

## Test/Build Signals
Build signal is successful compilation when pkey and hash headers are present. Runtime signals are correct pkey-aware mprotect behavior on hash systems and no accidental calls from radix-mode code paths.
