# Research: sources/linux/arch/s390/kernel/fpu.c

## Purpose
Implements s390 kernel-side save/restore helpers for floating-point control and vector register subsets, supporting both full userspace context switching and temporary kernel FPU use.

## Important APIs/Data Structures
- `__kernel_fpu_begin(struct kernel_fpu *state, int flags)` and `__kernel_fpu_end(...)`: save and later restore only the register classes requested by `flags` and permitted by `state->hdr.mask`.
- `load_fpu_state(struct fpu *state, int flags)` and `save_fpu_state(...)`: load/save task FPU state for context management.
- `struct kernel_fpu` and `struct fpu` carry the FPC value plus vector register arrays.
- Flag groups such as `KERNEL_FPC`, `KERNEL_VXR`, `KERNEL_VXR_LOW`, `KERNEL_VXR_HIGH`, and their subranges control partial saves.

## Control Flow
- Each helper first handles the floating-point control register if requested.
- On systems without vector extensions, the code falls back to classic FP save/load helpers.
- On vector-capable systems, the functions select an optimized path: full low/high halves, middle range, or smaller subranges, using `fpu_vstm`/`fpu_vlm`.
- `__kernel_fpu_begin` and `__kernel_fpu_end` intentionally mask requested flags against the previously active state to avoid touching register groups that were never live.

## Dependencies
- Depends on `asm/fpu.h` for register save/load primitives and capability checks such as `cpu_has_vx()`.
- Uses scheduler and CPU headers because these helpers participate in context-management paths.

## Integration Points
- Kernel code that temporarily uses vector or FP registers wraps execution with `__kernel_fpu_begin/end`.
- Task-switch, signal, and exception code use `save_fpu_state` and `load_fpu_state` to move architectural state between memory and hardware.
- The machine-check and crash paths also rely on the same underlying register layouts.

## Risks
- Flag misuse can under-save or over-restore register subsets, leading to silent corruption.
- The branching between vector-capable and legacy paths must stay aligned with the actual hardware feature state.
- Because the helpers optimize for partial ranges, any future layout change in vector numbering would require careful auditing.

## Test/Build Signals
- Exported symbols indicate this code is shared beyond a single file.
- Runtime coverage is broad: kernel vector users, task switching, and signal restore all depend on it.
- There are no dedicated tests here; failures typically surface as wrong computation results or user-context corruption after kernel FP use.
