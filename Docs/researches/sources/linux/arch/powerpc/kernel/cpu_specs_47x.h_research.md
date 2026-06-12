# Research: sources/linux/arch/powerpc/kernel/cpu_specs_47x.h

## Purpose
Provides the CPU specification table for 47x-family BookE cores, especially the 476 variants, with per-stepping feature and MMU capability selection.

## Important APIs/data structures
- `static struct cpu_spec cpu_specs[] __initdata`.
- Entries differentiate 476 DD2, 476fpe, ISS, and generic 476/47x cases.
- Key fields include `CPU_FTR_476_DD2`, `MMU_FTR_USE_TLBIVAX_BCAST`, and `MMU_FTR_LOCK_BCAST_INVAL`, plus `machine_check_47x`.

## Control flow
- Runtime CPU identification matches the current PVR against these entries in order.
- Specific DD2/FPE entries precede broad 47x matches so that errata-related feature flags can be attached before falling back to generic behavior.

## Dependencies
- Depends on BookE/47x feature macros, `struct cpu_spec`, and `machine_check_47x`.

## Integration points
- Included through `cpu_specs.h` when `CONFIG_PPC_47x` is set.
- Drives MMU invalidation behavior and machine-check routing for 47x systems.

## Risks
- Incorrectly tagging or omitting `CPU_FTR_476_DD2` would mis-handle stepping-specific behavior.
- Broadcast TLB invalidation flags are architecture-sensitive; wrong values could break SMP TLB coherency.

## Test/build signals
- Build signal is successful linkage for 47x kernels with `machine_check_47x`.
- Runtime signals include correct 47x CPU naming and expected TLB invalidation behavior on SMP systems.
