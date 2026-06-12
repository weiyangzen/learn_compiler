# Research: sources/linux/include/linux/cpumask_types.h

## Purpose
This header defines the fundamental cpumask storage types without the full cpumask API. It lets low-level headers refer to CPU mask types with minimal include dependencies.

## Important APIs/data structures
`typedef struct cpumask { DECLARE_BITMAP(bits, NR_CPUS); } cpumask_t;` defines the concrete bitmap-backed mask. `cpumask_bits(maskp)` exposes the underlying bitmap. `cpumask_var_t` is either `struct cpumask *` with `CONFIG_CPUMASK_OFFSTACK` or a one-element array of `struct cpumask` otherwise.

## Control flow
There is no runtime control flow. Compile-time configuration selects pointer-backed dynamic masks or inline stack/static masks.

## Dependencies
It depends on bit operations and thread/CPU count definitions for `DECLARE_BITMAP` and `NR_CPUS`.

## Integration points
It is included by cpumask users that need type declarations, including CPU topology, hotplug, cpufreq, IRQ affinity, and scheduler headers.

## Risks
`cpumask_var_t` intentionally behaves differently across configurations. Code must use cpumask helper functions rather than struct assignment or raw dereference assumptions, because off-stack allocations may contain only `nr_cpumask_bits` bits.

## Test/build signals
Build coverage should include both `CONFIG_CPUMASK_OFFSTACK=y` and `n`. Compiler warnings or memory errors around `cpumask_var_t` assignment are strong signals of misuse.
