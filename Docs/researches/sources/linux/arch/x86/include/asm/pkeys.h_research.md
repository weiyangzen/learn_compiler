# Research: sources/linux/arch/x86/include/asm/pkeys.h

## Purpose
Implements x86 memory-protection-key policy above the raw PKRU register, including per-mm allocation bookkeeping and execute-only key selection.

## Important APIs/Data Structures
- `arch_max_pkey()`, `arch_pkeys_enabled()`, and `arch_set_user_pkey_access()` define the top-level capability and policy hooks.
- `execute_only_pkey()` and `arch_override_mprotect_pkey()` gate their real implementations on `X86_FEATURE_OSPKE` and otherwise fall back to the default behavior.
- The `mm_pkey_allocation_map(mm)` helpers plus `mm_pkey_is_allocated()`, `mm_pkey_alloc()`, and `mm_pkey_free()` implement per-address-space key tracking.
- `vma_pkey()` extracts the key bits from `vm_flags`, tying VMAs back to the per-mm allocation model.

## Control Flow
Runtime flow starts with a feature check: without OSPKE, almost every advanced path collapses to the default key or no-op behavior. With OSPKE enabled, allocation walks the bitmap with `ffz()`, reserves keys in the mm context, and hides the execute-only key from normal user interfaces.

## Dependencies
- Includes: none.
- Externally supplied state or entry points referenced directly: `extern int arch_set_user_pkey_access(int pkey, unsigned long init_val)`, `extern int __execute_only_pkey(struct mm_struct *mm)`, `extern int __arch_override_mprotect_pkey(struct vm_area_struct *vma,`.
- Callable surface visible from this header includes `arch_set_user_pkey_access`, `cpu_feature_enabled`, `__execute_only_pkey`, `__execute_only_pkey`, `__arch_override_mprotect_pkey`, `mm_pkey_allocation_map`, `mm_set_pkey_allocated`, `mm_set_pkey_free`.

## Integration Points
- Used by mmap/mprotect code, PKRU-aware page-fault permission logic, and any userspace-visible pkey syscalls.
- Pairs with `pkru.h`, which provides the register-level helpers consumed when these logical keys are enforced.

## Risks
- The allocation bitmap is shared mm state; bugs here can leak keys across VMAs or free keys that are still in use.
- The execute-only key is intentionally special-cased, so changing its visibility rules can break ABI expectations or weaken protection semantics.

## Test/Build Signals
- Coverage should include OSPKE-enabled and OSPKE-disabled builds plus pkey allocation/free and mprotect-with-pkey paths.
