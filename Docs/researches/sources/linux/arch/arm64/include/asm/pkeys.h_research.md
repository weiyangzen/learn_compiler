# Research: sources/linux/arch/arm64/include/asm/pkeys.h

## Purpose
This header implements the arm64 side of Linux memory protection keys for userspace mappings. It translates generic VM/key management into arm64-specific limits and capability checks.

## Important APIs/data structures
Important definitions are `ARCH_VM_PKEY_FLAGS`, `arch_max_pkey()` returning 8, and `arch_set_user_pkey_access()`. Inline helpers include `arch_pkeys_enabled()`, `vma_pkey()`, `arch_override_mprotect_pkey()`, `execute_only_pkey()`, `mm_pkey_is_allocated()`, `mm_pkey_alloc()`, and `mm_pkey_free()`. Allocation state is tracked via `mm->context.pkey_allocation_map` through macros like `mm_set_pkey_allocated()`.

## Control flow
The runtime flow is simple: if the hardware does not report `system_supports_poe()`, allocation returns `-1` and keys are effectively unavailable. Otherwise `mm_pkey_alloc()` checks the allocation bitmap, finds the first zero bit with `ffz()`, marks it allocated, and returns the key index. `arch_override_mprotect_pkey()` preserves an explicit caller-supplied key or falls back to the VMA’s encoded key. Execute-only mappings are intentionally not represented with a pkey because arm64 uses EPAN/PAN3 instead.

## Dependencies
The header depends on generic VM flag definitions and MM structures supplied by the surrounding kernel includes, plus the arm64 capability helper `system_supports_poe()` from CPU feature plumbing.

## Integration points
It integrates with generic `pkey_alloc()`, `pkey_free()`, VMA protection updates, and the later page-table permission checks that interpret pkey bits and overlay state. The actual access semantics are enforced elsewhere, notably through PTE encoding and POR register checks in page-table code.

## Risks
The header assumes `mm->context.pkey_allocation_map` exists and is kept coherent. Because execute-only is handled outside pkeys, generic callers that assume x86-like execute-only pkey semantics would be wrong on arm64. Allocation logic is bitmap-based and small, so off-by-one errors or mismatched `arch_max_pkey()` values would immediately corrupt key management.

## Test/build signals
Coverage comes from builds with and without POE support and runtime exercise of `pkey_alloc`, `pkey_free`, and `mprotect` on arm64 systems that implement the feature. There are no direct self-tests here; failures show up as incorrect pkey allocation, broken access enforcement, or inability to use pkeys on capable hardware.
