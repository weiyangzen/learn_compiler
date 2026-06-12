# Research: sources/linux/arch/powerpc/include/asm/pkeys.h

## Purpose
Defines PowerPC memory protection-key policy, allocation bookkeeping, and mprotect/user-access hooks for Book3S 64-bit systems.

## Important APIs/data structures
- `num_pkey` and `reserved_allocation_mask` describe hardware capacity and reserved key slots.
- `ARCH_VM_PKEY_FLAGS`, `PKEY_DISABLE_EXECUTE`, and `PKEY_ACCESS_MASK` define PowerPC-specific VMA flag and permission masks.
- Inline helpers include `pkey_to_vmflag_bits()`, `vma_pkey()`, `arch_max_pkey()`, `mm_pkey_is_allocated()`, `mm_pkey_alloc()`, `mm_pkey_free()`, `arch_override_mprotect_pkey()`, `arch_set_user_pkey_access()`, and `arch_pkeys_enabled()`.
- External hooks `execute_only_pkey()`, `__arch_override_mprotect_pkey()`, and `pkey_mm_init()` connect to implementation code.

## Control flow
The mm tracks allocated pkeys in `mm->context.pkey_allocation_map`. Allocation finds the first zero bit with `ffz()`, free clears the bit, mprotect may override a default key choice, and user access updates reject attempts to restrict pkey 0.

## Dependencies
Depends on jump labels, firmware/MMU feature checks, and the Book3S 64-bit backend header `asm/book3s/64/pkeys.h`.

## Integration points
Used by mmap/mprotect, execute-only mapping setup, and per-mm initialization on pkey-capable PowerPC systems.

## Risks
This is permission-management logic. The distinction between reserved keys, pkey 0, and user-selected keys is security-sensitive and must stay consistent with hardware capability reporting.

## Test/build signals
Signals include Book3S 64-bit builds with pkey support, allocation/free coverage, execute-only setup, and user pkey-access syscalls.
