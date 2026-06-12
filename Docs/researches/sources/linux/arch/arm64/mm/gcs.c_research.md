# Research: sources/linux/arch/arm64/mm/gcs.c

## Purpose
This file implements ARM64 Guarded Control Stack support for userspace: allocation, syscall mapping, task mode programming, and PRCTL-style status get/set/lock helpers.

## Important APIs/Data Structures
Important APIs are `gcs_alloc_thread_stack()`, `map_shadow_stack` syscall, `gcs_set_el0_mode()`, `gcs_free()`, `arch_set_shadow_stack_status()`, `arch_get_shadow_stack_status()`, and `arch_lock_shadow_stack_status()`. Key task state lives in `task->thread.gcs_*` fields such as `gcspr_el0`, `gcs_base`, `gcs_size`, `gcs_el0_mode`, and `gcs_el0_locked`.

## Control Flow
The file first computes a suitable GCS size, either from explicit input or `RLIMIT_STACK/2` clamped to `PAGE_SIZE..2G`. Thread creation may allocate or inherit a shadow stack depending on clone flags. The `map_shadow_stack` syscall allocates a region, optionally seeds a cap token and marker, and enforces alignment/overflow checks. Mode-setting helpers validate feature support and compatibility mode before allocating a stack for first enable and programming `SYS_GCSCRE0_EL1`/`SYS_GCSPR_EL0`.

## Dependencies
It depends on MM mapping helpers, syscalls, CPU feature checks, and GCS architecture definitions. The object is built only with `CONFIG_ARM64_GCS` via [`sources/linux/arch/arm64/mm/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/Makefile).

## Integration Points
Fault-time validation in [`sources/linux/arch/arm64/mm/fault.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/fault.c) recognizes GCS accesses and `VM_SHADOW_STACK` rules that this file enables. It also integrates with task creation, prctl-like shadow stack controls, and userspace-visible syscall ABI.

## Risks
The main risks are allocating or freeing the wrong range, misprogramming EL0 mode bits, and getting token placement wrong in `map_shadow_stack`. Because the feature is security-sensitive, permissiveness bugs matter as much as crashes.

## Test/Build Signals
Signals are config-gated build success, correct syscall validation for alignment and flags, correct enable/lock semantics across threads, and expected faults when normal writes target GCS pages or GCS operations target normal pages.
