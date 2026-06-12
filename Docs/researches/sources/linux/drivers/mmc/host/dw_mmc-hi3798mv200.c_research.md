# Research: sources/linux/drivers/mmc/host/dw_mmc-hi3798mv200.c

## Purpose

Adds HiSilicon Hi3798MV200-specific DW MMC support, including sample/drive phase clocks, CIU clock-rate updates, DLL tuning mode control through a syscon regmap, and mixed-mode tuning.

## Important APIs and Data Structures

- `struct dw_mci_hi3798mv200_priv` stores sample/drive clocks, a CRG regmap, and the SAP DLL register offset.
- `dw_mci_hi3798mv200_init()` gets enabled phase clocks and looks up `"hisilicon,sap-dll-reg"`.
- `dw_mci_hi3798mv200_set_ios()` toggles phase/HS400 register bits, sets `ciu_clk` to `ios->clock`, refreshes `host->bus_hz`, and applies phase map values.
- `dw_mci_hi3798mv200_enable_tuning()` and `disable_tuning()` toggle `SAP_DLL_CTRL_DLLMODE`.
- `dw_mci_hi3798mv200_execute_tuning_mix_mode()` scans 45-degree sample phases while treating the hardware `FIND_EDGE` bit as a failed sample.

## Control Flow

Probe passes `hi3798mv200_data` into common DW platform registration. Init resolves required clocks and syscon state. `set_ios` updates controller mode bits and applies phase-map degrees from device tree. Tuning clears DLL mode, tests each phase with `mmc_send_tuning()`, observes both command result and tuning edge status, disables tuning mode, stores the chosen sample phase into multiple timing entries, programs the sample clock, and clears interrupt status.

## Dependencies

The file depends on clk, syscon/regmap, OF phandle arguments, MMC timing constants, and DW MMC platform/common headers.

## Integration Points

It binds `"hisilicon,hi3798mv200-dw-mshc"` and integrates through `dw_mci_drv_data` callbacks. Device tree phase maps parsed by the common DW core are consumed by `set_ios`, while the HiSilicon DLL phandle provides tuning control.

## Risks

The driver warns but continues if a phase-map entry is missing, which can leave timing dependent on clock defaults. Tuning mode must be disabled after scanning; early returns on disable failure propagate an error but may leave phase state partially updated. The selected tuning phase is copied to HS200, HS400, and SDR104, assuming one sample setting is valid for all high-speed modes.

## Test and Build Signals

Probe should verify both clocks and the SAP DLL regmap. Runtime signals include successful rate updates, no missing phase warnings for active timings, tuning success with a selected 45-degree phase, and clean common-platform removal using devm-managed clocks.
