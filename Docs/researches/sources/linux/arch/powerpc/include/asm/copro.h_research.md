# Research: sources/linux/arch/powerpc/include/asm/copro.h

## Purpose
Declares helper interfaces for coprocessor-assisted PowerPC MM fault handling and SLB calculation.

## Important APIs/data structures
`struct copro_slb` carries computed `esid` and `vsid` values. `copro_handle_mm_fault()` exposes a coprocessor-aware page-fault entry point, and `copro_calculate_slb()` computes an SLB mapping for an effective address.

## Control flow
Fault-handling code can delegate effective-address faults into `copro_handle_mm_fault()`. Separate callers can request SLB translation state via `copro_calculate_slb()` before touching coprocessor state.

## Dependencies
Depends on `linux/mm_types.h` for `struct mm_struct` and `vm_fault_t`.

## Integration points
Intended for PowerPC coprocessor runtimes, likely SPU-style or similar accelerators that mirror or depend on host MM mappings.

## Risks
This interface sits on the MM fault boundary, so incorrect SLB derivation or fault return handling would surface as hard-to-debug address translation failures.

## Test/build signals
Build signals are successful linkage from coprocessor fault code. Runtime confidence comes from coprocessor memory-access tests and MM fault recovery paths.
