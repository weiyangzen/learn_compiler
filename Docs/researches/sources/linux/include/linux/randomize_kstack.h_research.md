# Research: sources/linux/include/linux/randomize_kstack.h

## Purpose
This header provides the syscall-entry helper for randomizing kernel stack offset when `CONFIG_RANDOMIZE_KSTACK_OFFSET` is enabled.

## Important APIs/data structures
`randomize_kstack_offset` is a static key controlling whether offset randomization runs. `__kstack_alloca` selects uninitialized alloca when supported. `KSTACK_OFFSET_MAX(x)` masks entropy to a bounded, aligned stack offset. `kstack_rnd_state` is a per-CPU `rnd_state`. `get_kstack_offset()` samples per-CPU pseudo-random state. `add_random_kstack_offset()` conditionally allocates a random stack-sized region and keeps it live through an empty asm barrier.

## Control flow
On syscall entry, after user registers are saved, code calls `add_random_kstack_offset()`. If the static key is active, it samples the per-CPU random state, masks the offset, performs a bounded stack allocation, and prevents the compiler from discarding it.

## Dependencies
When enabled it includes kernel, jump label, percpu definitions, and prandom headers. It depends on `CONFIG_64BIT` for offset masking, compiler support for alloca variants, and static-branch infrastructure. When disabled, the macro compiles to an empty statement.

## Integration points
Architecture syscall entry paths include this helper to add stack layout entropy. Selftests referenced by the header validate resulting stack entropy.

## Risks
This deliberately uses alloca in a constrained way; changing the mask can increase stack pressure or reduce alignment. The helper is intended only for syscall entry and should not be reused elsewhere. Per-CPU random state access temporarily disables migration through `get_cpu_var()`.

## Test/build signals
Build both enabled and disabled configurations, 32-bit and 64-bit. Runtime signals include stack entropy selftests, syscall stress testing, and static-key default behavior from `CONFIG_RANDOMIZE_KSTACK_OFFSET_DEFAULT`.
