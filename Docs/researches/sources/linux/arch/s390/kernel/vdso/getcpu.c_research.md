# Research: sources/linux/arch/s390/kernel/vdso/getcpu.c

## Purpose
- Implements the s390 vDSO `getcpu` fast path by reading the CPU number from the TOD programmable field and returning a fixed NUMA node of zero.

## Important APIs and Data Structures
- `__s390_vdso_getcpu(unsigned *cpu, unsigned *node, void *unused)`: exported vDSO helper.
- `union tod_clock`: used to decode the programmable-field subcomponent after `store_tod_clock_ext()`.

## Control Flow
- Reads the extended TOD clock, copies `clk.pf` to `*cpu` when requested, sets `*node` to zero when requested, and returns success.

## Dependencies
- The kernel must initialize the TOD programmable field per CPU via `vdso_getcpu_init()` in `vdso.c`.
- Uses s390 TOD access instructions available in vDSO context.

## Integration Points
- Wrapped and exported as `__kernel_getcpu` by the vDSO assembly wrappers and linker script.

## Risks
- If the programmable field is not updated correctly on CPU bring-up/migration assumptions, `getcpu` can report stale or wrong CPU IDs.
- NUMA is hardcoded to zero, matching current s390 expectations but not a generic NUMA-aware interface.

## Test/Build Signals
- Runtime signal is correct `getcpu(2)`/glibc fast-path behavior without a syscall fallback.
