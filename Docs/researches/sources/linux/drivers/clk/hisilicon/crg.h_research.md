# Research: sources/linux/drivers/clk/hisilicon/crg.h

## Purpose
Declares the small abstraction used by HiSilicon CRG platform drivers to pair SoC-specific clock register/unregister callbacks with shared runtime state.

## Important APIs/Data Structures
`struct hisi_crg_funcs` contains function pointers for `register_clks()` and `unregister_clks()`. `struct hisi_crg_dev` bundles the resulting `hisi_clock_data`, optional `hisi_reset_controller`, and the selected function table.

## Control Flow
No executable logic lives here; the structures support probe-time dispatch in CRG drivers such as `crg-hi3516cv300.c` and `crg-hi3798cv200.c`.

## Dependencies
Forward-declares the shared clock and reset controller types. Assumes inclusion in files that also see `struct platform_device` from Linux headers.

## Integration Points
Acts as the contract between OF match data and the generic probe/remove paths in the concrete CRG drivers.

## Risks
The interface is intentionally minimal, so all lifetime and error-handling policy lives in callers. A mismatched function table or missing reset cleanup in a user of this header can cause probe/remove asymmetry.

## Test/Build Signals
Compile-time coverage comes from inclusion by the HiSilicon CRG drivers. Runtime validation is indirect: successful match-data dispatch proves these structures are populated correctly.
