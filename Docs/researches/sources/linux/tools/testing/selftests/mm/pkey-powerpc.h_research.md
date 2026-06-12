# Research: sources/linux/tools/testing/selftests/mm/pkey-powerpc.h

## Purpose
This header adapts the generic pkey selftests to powerpc64. It models AMR-based protection keys, powerpc signal context fields, platform-specific reserved keys, and subpage-protection allocation coverage.

## Important APIs/data structures
Important definitions include `NR_PKEYS`, the three `NR_RESERVED_PKEYS_*` variants, `PKEY_BITS_PER_PKEY`, `HPAGE_SIZE`, `PAGE_SIZE`, `PKEY_DISABLE_ACCESS`, `PKEY_DISABLE_WRITE`, and signal-context macros such as `MCONTEXT_IP()` and `MCONTEXT_TRAPNO()`. Inline helpers include `__read_pkey_reg()`, `__write_pkey_reg()`, `pkey_bit_position()`, `cpu_has_pkeys()`, `arch_is_powervm()`, `get_arch_reserved_keys()`, and `malloc_pkey_with_mprotect_subpage()`.

## Control flow
Generic tests call into these helpers through `pkey-helpers.h`. AMR is read and written with `mfspr`/`mtspr 0xd` sequences. Reserved key counting depends on page size and PowerVM detection via device-tree files. The subpage allocation helper maps memory, tries `__NR_subpage_prot`, and then applies `mprotect_pkey()`.

## Dependencies
The header depends on powerpc signal register layout macros, `sysconf(_SC_PAGESIZE)`, device-tree sysfs/procfs presence, and the `__NR_subpage_prot` syscall number. It also uses generic pkey helper functions and assertions supplied by the including test.

## Integration points
It supports `protection_keys.c` and `pkey_sighandler_tests.c` on powerpc64. The file connects tests to AMR state, pkey allocation limits, execute-only reserved-key behavior, and powerpc-specific subpage permission behavior.

## Risks
`cpu_has_pkeys()` always returns true, so unsupported configurations are detected only through later kernel syscall behavior. Reserved-key accounting is platform-dependent and can cause allocation exhaustion expectations to be wrong if firmware detection changes. The execute-only fault helper intentionally returns without provoking a fault because the signal handler cannot safely restore reserved exec-only permissions.

## Test/build signals
Build success validates powerpc register and syscall definitions. Runtime signals include successful AMR reads/writes, correct pkey allocation exhaustion counts for 4K or 64K page modes, and either a working subpage path or `PTR_ERR_ENOTSUP` fallback from the subpage allocator.
