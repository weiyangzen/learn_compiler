# Research: sources/linux/drivers/net/ethernet/sfc/mcdi_pcol_mae.h

## Purpose
This header supplies a small missing MCDI protocol definition for Solarflare/Xilinx Match-Action Engine support. It fills a gap in the generated or shared `mcdi_pcol.h` definitions so MAE action-set allocation code can pass a null counter-list identifier.

## Important APIs/Data Structures
- `MC_CMD_MAE_COUNTER_LIST_ALLOC_OUT_COUNTER_LIST_ID_NULL` is defined as `0xffffffff`, a sentinel counter-list ID that is guaranteed not to represent a real MAE counter list.
- The file is protected by `MCDI_PCOL_MAE_H` and has no functions or structs.

## Control Flow
There is no runtime control flow. Including code uses this symbolic constant when constructing MAE-related MCDI requests.

## Dependencies
The file depends only on the MCDI naming contract used by the SFC driver. It intentionally complements `mcdi_pcol.h`, which does not yet contain this unreleased API value.

## Integration Points
The constant is intended for callers of `MC_CMD_MAE_ACTION_SET_ALLOC` that need to state "no counter list". It integrates with the SFC TC/MAE path through normal preprocessor inclusion.

## Risks
Because this is a hand-maintained protocol value outside the main MCDI protocol header, it can drift if firmware later publishes a different name or semantics. Incorrect value changes would make action-set allocation attach the wrong counter list or fail firmware validation.

## Test/Build Signals
Build signals are simple: any MAE source including this header should compile without missing-symbol errors. Runtime validation is indirect through MAE action-set allocation paths that use the null counter-list ID and expect firmware to accept it.
