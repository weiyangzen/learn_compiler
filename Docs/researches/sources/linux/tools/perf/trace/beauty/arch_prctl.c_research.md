# Research: sources/linux/tools/perf/trace/beauty/arch_prctl.c

## Purpose
This file formats x86 `arch_prctl` syscall command arguments as symbolic `ARCH_*` names for `perf trace`.

## Important APIs/data structures
It includes the generated `x86_arch_prctl_code_array.c` table, defines three offset-aware `struct strarray` instances, groups them in `x86_arch_prctl_codes[]`, and wraps them in `struct strarrays`. The exported formatter is `syscall_arg__scnprintf_x86_arch_prctl_code()`.

## Control flow
The syscall formatter reads `arg->val`, then calls `x86_arch_prctl__scnprintf_code()`. That helper delegates to `strarrays__scnprintf()`, which searches the grouped string arrays and falls back to the numeric format `%#x` when no symbolic entry exists.

## Dependencies
The file depends on `beauty.h`, Linux `scnprintf` support through kernel-style headers, and generated arch-prctl arrays. The generated arrays are derived from x86 UAPI `prctl.h` constants.

## Integration points
`beauty.h` exposes this formatter as `SCA_X86_ARCH_PRCTL_CODE`. Syscall argument format tables can attach it to the `arch_prctl` command argument.

## Risks
The x86 command space is sparse, requiring correct offsets across multiple arrays. Stale generated arrays will omit newer commands. The formatter is x86-specific and should not be applied to other architecture syscall semantics.

## Test/build signals
Build success requires the generated array file. Runtime validation is `perf trace` printing names such as `ARCH_SET_FS` instead of raw numeric command values.
