# Research: sources/linux/include/linux/mman.h

## Purpose
This header bridges user-visible `mmap()`/`mprotect()` flags with internal VM flags, overcommit accounting, and architecture overrides. It provides defaults for optional map/protection bits and helpers used by core memory mapping code.

## Important APIs/data structures
- `LEGACY_MAP_MASK` lists historically accepted flags when a file operation does not provide its own mmap validation.
- `sysctl_overcommit_memory`, `vm_committed_as`, `vm_committed_as_batch`, `mm_compute_batch()`, `vm_memory_committed()`, and `vm_commit_limit()` support virtual memory overcommit accounting.
- `vm_acct_memory()` and `vm_unacct_memory()` update committed memory using the percpu counter batch.
- `arch_calc_vm_prot_bits()`, `arch_calc_vm_flag_bits()`, `arch_validate_prot()`, `arch_validate_flags()`, and `arch_memory_deny_write_exec_supported()` are architecture extension hooks with generic defaults.
- `calc_vm_prot_bits()` and `calc_vm_flag_bits()` translate user `PROT_*` and `MAP_*` bits into internal `VM_*` flags.

## Control flow
Mapping setup validates user flags, translates protection and mapping flags into VMA flags, and accounts committed memory through the percpu committed counter. Architecture code can add protection-key or platform-specific flag handling by overriding the macros before this header's defaults apply.

## Dependencies
The header includes filesystem and MM definitions, percpu counters, atomics, and UAPI `linux/mman.h`. It depends on `VM_*` flag definitions from the broader MM headers and on optional architecture-provided `asm/mman.h` macros.

## Integration points
The helpers feed `mmap()`, `mprotect()`, overcommit enforcement, and memory deny-write-exec policy. `LEGACY_MAP_MASK` interacts with file `mmap_validate` behavior. Architecture overrides integrate platform-specific protection bits and flag validation with generic VM setup.

## Risks
Incorrect flag translation can grant wrong permissions, disable expected huge-page behavior, or reject valid platform-specific mappings. Overcommit accounting must stay balanced; missing `vm_unacct_memory()` calls or wrong page counts skew system-wide commit limits. Compatibility defaults that define absent `MAP_*` values to zero must not mask real architecture semantics.

## Test/build signals
Build with architectures that override and do not override the `arch_*` hooks. Runtime coverage should include `mmap()`, `mprotect()`, `MAP_FIXED`, `MAP_LOCKED`, `MAP_SYNC`, hugepage flags, stack mappings, overcommit policies, and memory deny-write-exec paths.
