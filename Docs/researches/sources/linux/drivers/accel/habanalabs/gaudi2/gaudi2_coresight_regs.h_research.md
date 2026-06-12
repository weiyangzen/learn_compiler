# Research: sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_coresight_regs.h

## Purpose
`gaudi2_coresight_regs.h` normalizes register offsets for Gaudi2 coresight-related blocks. Instead of hard-coding per-instance absolute addresses everywhere, it derives reusable offsets from one representative block for funnels, ETFs, STMs, SPMUs, and BMONs, plus shared lock/unlock offsets. This lets the implementation in `gaudi2_coresight.c` treat each component instance uniformly once it has a base address.

## Important APIs/data structures
- This file is entirely macro-based. Key groups are:
  - Funnel offsets: `mmFUNNEL_*_OFFSET`
  - ETF offsets: `mmETF_*_OFFSET`
  - STM offsets: `mmSTM_*_OFFSET`
  - SPMU offsets: `mmSPMU_*_OFFSET`
  - BMON offsets: `mmBMON_*_OFFSET`
- The shared unlock interface is abstracted as:
  - `mmCORESIGHT_UNLOCK_REGISTER_OFFSET`
  - `mmCORESIGHT_UNLOCK_STATUS_REGISTER_OFFSET`
  These are aliased to STM lock-access/status offsets, implying a common coresight lock-register layout across supported blocks.
- The macros are defined by subtracting a component base such as `mmDCORE0_TPC0_EML_STM_BASE` from absolute register symbols generated in the Gaudi2 register headers.

## Control flow
- There is no executable control flow here, but the offset definitions directly shape runtime behavior in `gaudi2_coresight.c`.
- The implementation resolves a component base from its static tables, then adds one of these offsets to perform the actual read, write, unlock, poll, or dump operation.
- Because the offsets are assumed to be invariant across all instances of a block class, the correctness of the runtime control flow depends on that hardware-layout regularity holding true.

## Dependencies
- Includes `gaudi2_masks.h`, `../include/gaudi2/gaudi2_coresight.h`, and `gaudi2P.h`.
- Depends on the generated Gaudi2 register-name namespace brought in transitively from `gaudi2_masks.h` via `gaudi2_regs.h`; every offset macro references absolute `mm...` register symbols from that register database.
- Uses no functions, but it relies on consistent naming and base/register relationships in the generated register headers.

## Integration points
- `gaudi2_coresight.c` is the direct consumer. All per-component configurators use these offset macros when programming STM/ETF/ETR-adjacent blocks, bus monitors, and SPMUs.
- The inclusion of `gaudi2_coresight.h` ties the offsets to the logical component-ID enums and debug parameter shapes used by the public debug interface.
- Through `gaudi2P.h`, this header sits inside the Gaudi2 private-driver include graph and is part of the compile-time contract for coresight programming.

## Risks
- The file assumes “same offsets for all” within each block class. If a future hardware revision introduces layout drift for a subset of units, the macros will stay syntactically valid but produce wrong accesses.
- Offset correctness is opaque at the call site: errors in a single macro definition can affect every instance of that block type.
- The unlock-offset aliasing to STM lock registers assumes a common coresight lock model. If any target block deviates, unlock polling will fail or falsely succeed.
- Because many offsets are derived from one representative TPC0 block, generated register renames or missing symbols can cause broad compile failures.

## Test/build signals
- Build-time signal quality is high: these macros depend on named register symbols, so missing or renamed generated registers will fail compilation quickly.
- Runtime verification is indirect through the behavior of `gaudi2_coresight.c`: unlock timeouts, ETF/STM polling failures, or incorrect counter reads are the practical signs that an offset macro is wrong.
- The file has no standalone tests, so confidence comes from successful trace, monitor, and counter operations across multiple block instances.
