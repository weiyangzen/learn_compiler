# Research: sources/linux/drivers/usb/dwc3/dwc3-generic-plat.c

## Purpose
`dwc3-generic-plat.c` is a flattened generic platform glue driver for SoCs that need modest wrapper setup but do not use a child `snps,dwc3` node. It handles resets, bulk clocks, optional platform init hooks, optional property overrides, direct DWC3 core probing, and wrapper-level PM.

## Important APIs/Data Structures
`struct dwc3_generic` embeds `struct dwc3` and stores the parent device, enabled bulk clocks, clock count, and reset control array. `struct dwc3_generic_config` provides an optional `init()` hook and `struct dwc3_properties` overrides. Platform init hooks include `dwc3_eic7700_init()` for ESWIN syscon programming and `dwc3_spacemit_k1_init()` for optional host VBUS regulator enablement.

## Control Flow
Probe allocates `struct dwc3_generic`, gets the memory resource, obtains optional exclusive resets, asserts and deasserts them with a short delay, registers a devm reset-assert cleanup action, enables all clocks through `devm_clk_bulk_get_all_enabled()`, fills `struct dwc3_probe_data` with `ignore_clocks_and_resets = true`, applies compatible match properties/init hook when present, and calls `dwc3_core_probe()`. Remove calls `dwc3_core_remove()`.

System suspend calls common `dwc3_pm_suspend()` and then disables wrapper clocks. Resume enables clocks first and then calls `dwc3_pm_resume()`. Runtime PM forwards directly to `dwc3_runtime_suspend()`, `dwc3_runtime_resume()`, and `dwc3_runtime_idle()`.

## Dependencies
The driver depends on platform resources, reset arrays, bulk clocks, syscon/regmap for EIC7700, optional regulators for Spacemit K1 host VBUS, USB role mode helpers, and local `glue.h`/DWC3 core APIs.

## Integration Points
This file integrates with DWC3 by embedding `struct dwc3` and using `dwc3_core_probe()` instead of OF child population. It passes compatible-specific `DWC3_DEFAULT_PROPERTIES` or `gsbuscfg0_reqinfo` overrides into common core property handling. Supported compatibles include `spacemit,k1-dwc3`, `spacemit,k3-dwc3`, `fsl,ls1028a-dwc3`, `eswin,eic7700-dwc3`, and `starfive,jhb100-dwc3`.

## Risks
This glue driver assumes one memory resource directly covers the DWC3 core and wrapper use cases. Reset sequencing is simple and may not fit hardware with stricter timing. `devm_clk_bulk_get_all_enabled()` hides individual clock names but also requires all listed clocks to be valid. Platform init hooks touch syscon or regulators before the DWC3 core probes; incorrect firmware properties can fail the whole controller. PM ordering must preserve register access: resume enables wrapper clocks before common DWC3 resume, while suspend disables them after common DWC3 suspend.

## Test/Build Signals
Build with reset, clk, regmap/syscon, regulator, PM, and DWC3 core support. Runtime signals include successful reset assert/deassert, positive clock count or valid zero-clock operation, compatible-specific init success, direct DWC3 core registration, and clean system/runtime PM transitions without accessing registers while wrapper clocks are disabled.
