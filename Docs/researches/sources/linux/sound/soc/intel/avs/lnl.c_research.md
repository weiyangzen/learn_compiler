# Research: sources/linux/sound/soc/intel/avs/lnl.c

## Purpose
Provides Lunar Lake/Future Core Library-specific core stall handling for AVS platforms with alternate HDA link behavior.

## Important APIs/data structures
The file exports `avs_lnl_core_stall()`, which wraps common `avs_dsp_core_stall()` and touches multi-link control registers when unstaling.

## Control flow
On unstall, it iterates HDA extended links and enables offload routing (`AZX_ML_LCTL_OFLEN`) for each link before delegating to the generic DSP core stall operation. For stall requests, it just calls the common stall path.

## Dependencies
Depends on AVS device structures, HDA extended bus link list, ML link registers, and common DSP stall implementation.

## Integration points
Used by platform ops for LNL/PTL/FCL-style specs where link interrupts must be routed to DSP firmware after unstall. It complements the `lnl_hipc_spec` and ACE/ALTHDA attributes selected in `core.c`.

## Risks
The operation assumes link list and ML registers are initialized before unstall. Enabling offload on every link may be too broad for future hardware variants if selective routing is needed.

## Test/build signals
Build signal is linkage into platform ops outside this file. Runtime validation is firmware boot and link interrupt routing on LNL/FCL-class hardware.
