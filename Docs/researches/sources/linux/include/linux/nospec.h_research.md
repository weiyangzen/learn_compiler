# Research: sources/linux/include/linux/nospec.h

## Purpose
`nospec.h` provides helpers for mitigating speculative execution bounds-check bypasses. Its main role is to sanitize array indices after a conventional bounds check so transient execution cannot use an out-of-range index to access secret-dependent memory.

## Important APIs/Data Structures
- `barrier_nospec()` is an architecture-overridable speculation barrier; it is a no-op if the architecture does not provide one.
- `array_index_mask_nospec(index, size)` returns all bits set when `index < size`, or zero otherwise.
- `array_index_nospec(index, size)` masks a checked index to stay within `[0, size)`.
- `arch_prctl_spec_ctrl_get()`, `arch_prctl_spec_ctrl_set()`, and `arch_seccomp_spec_mitigate()` expose architecture speculation-control hooks.

## Control Flow
Callers perform a normal bounds check, then call `array_index_nospec()` inside the checked block before indexing. The macro copies arguments to temporaries, validates that both fit in `long`, computes the mask via `array_index_mask_nospec()`, and returns the masked index. The mask helper hides the index from optimizer assumptions before evaluating the arithmetic.

## Dependencies
The header depends on `linux/compiler.h` for optimizer and build assertions, and `asm/barrier.h` for architecture-specific speculation barriers. It forward-declares `struct task_struct` for prctl and seccomp hooks.

## Integration Points
Security-sensitive array lookups in syscall, eBPF, file descriptor, and device paths can use `array_index_nospec()` after validation. Architecture code implements the prctl/seccomp hooks to expose or enforce CPU mitigation state.

## Risks
The helper is only effective when used after an explicit bounds check and before the load whose transient behavior matters. Passing types wider than `long` triggers build errors. `size == 0` must still be considered by callers because the arithmetic assumes the normal checked-index pattern.

## Test/Build Signals
Build signals include successful compilation on architectures with and without custom `array_index_mask_nospec()` or `barrier_nospec()`. Security regression tests should inspect vulnerable lookup patterns and confirm sanitization remains adjacent to the guarded access.
