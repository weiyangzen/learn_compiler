# Research: sources/linux/arch/x86/mm/pkeys.c

## Purpose
This file implements x86 memory-protection-key policy above the raw hardware feature. It manages execute-only pkeys, overrides plain `mprotect()` behavior when necessary, and exposes the initial PKRU mask through boot parameters and debugfs.

## Important APIs/data structures
- `__execute_only_pkey()` allocates and programs an execute-only key for an `mm_struct`.
- `__arch_override_mprotect_pkey()` decides which pkey a plain `mprotect()` should use.
- `init_pkru_value` stores the default PKRU mask applied at `execve()` time.
- Debugfs support uses `init_pkru_read_file()`, `init_pkru_write_file()`, and `fops_init_pkru`.
- Boot setup hook: `__setup("init_pkru=", setup_init_pkru)`.

## Control flow
- For execute-only mappings, `__execute_only_pkey()` lazily allocates a pkey, checks whether PKRU already denies read/write for it, and if needed programs PKRU through `arch_set_user_pkey_access()`.
- `__arch_override_mprotect_pkey()` preserves explicit `mprotect_pkey()` requests, assigns the execute-only pkey for `PROT_EXEC`, or reverts exec-only mappings back to `ARCH_DEFAULT_PKEY` when protections broaden.
- `create_init_pkru_value()` exposes `init_pkru` in debugfs when OSPKE exists.
- `setup_init_pkru()` allows boot-time override of the default PKRU value.

## Dependencies
- Depends on generic pkey management (`mm_pkey_alloc()`, `mm_set_pkey_free()`, `vma_pkey()`), PKRU helpers, and x86 feature checks.
- Uses debugfs and simple user-buffer parsing for runtime tuning.

## Integration points
- `pgprot.c` translates VMA pkey bits into actual PTE protection bits; this file decides higher-level policy for those bits.
- Exec-only VMA handling in generic MM depends on the override logic here to map `PROT_EXEC` onto a real pkey when available.

## Risks
- Execute-only behavior depends on both VMA metadata and live PKRU state; either side drifting can silently broaden access.
- The debugfs writer rejects obviously dangerous pkey-0 restrictions, but other invalid PKRU combinations can still surprise userspace.

## Test/build signals
- `late_initcall(create_init_pkru_value)` is the main feature-exposure signal.
- Debugfs file `init_pkru` provides a runtime inspection and mutation surface when OSPKE is available.
- No dedicated selftests appear in this file.
