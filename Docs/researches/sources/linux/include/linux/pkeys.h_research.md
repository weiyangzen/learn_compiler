# Research: sources/linux/include/linux/pkeys.h

## Purpose
Provides the generic memory protection keys interface and fallback implementations for architectures without pkey support.

## Important APIs/Data Structures
Defines `ARCH_DEFAULT_PKEY` and, when `CONFIG_ARCH_HAS_PKEYS` is unset, fallback macros for max pkey, execute-only pkey, mprotect override, execute-only dedication, and VM flag masks. Inline fallback functions include `vma_pkey()`, `mm_pkey_is_allocated()`, `mm_pkey_alloc()`, `mm_pkey_free()`, `arch_set_user_pkey_access()`, and `arch_pkeys_enabled()`.

## Control Flow
Architecture-capable builds include `asm/pkeys.h`. Other builds resolve all pkey operations to defaults: only pkey 0 is allocated, allocation fails, free fails with `-EINVAL`, and runtime support reports false.

## Dependencies
Includes `linux/mm.h` and conditionally includes `asm/pkeys.h`.

## Integration Points
Memory-management code can call pkey helpers without architecture-specific guards. Architecture headers supply the real implementation when enabled.

## Risks
Fallback allocation returns `-1`, not a kernel errno-style negative code tied to a named constant. Callers must not assume pkey features exist unless `arch_pkeys_enabled()` or architecture configuration says so.

## Test/Build Signals
Compile architectures with and without `CONFIG_ARCH_HAS_PKEYS`. Tests should verify default pkey behavior and that unsupported pkey allocation/free paths fail predictably.
