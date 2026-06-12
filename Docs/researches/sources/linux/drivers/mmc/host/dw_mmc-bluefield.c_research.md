# Research: sources/linux/drivers/mmc/host/dw_mmc-bluefield.c

## Purpose

Provides Mellanox/NVIDIA BlueField-specific glue for the Synopsys DesignWare MMC core. It customizes UHS sample/drive fields and implements eMMC hardware reset through an ARM SMCCC secure monitor call.

## Important APIs and Data Structures

- `dw_mci_bluefield_set_ios()` writes BlueField-specific sample and drive values into `UHS_REG_EXT`.
- `dw_mci_bluefield_hw_reset()` calls `arm_smccc_smc()` with `BLUEFIELD_SMC_SET_EMMC_RST_N`.
- `bluefield_drv_data` supplies `.set_ios` and `.hw_reset` callbacks to the DW MMC core.
- `dw_mci_bluefield_match[]` binds `"mellanox,bluefield-dw-mshc"`.

## Control Flow

The platform probe calls `dw_mci_pltfm_register()` with `bluefield_drv_data`. During MMC `set_ios`, the common DW core calls the BlueField callback to update sample and drive fields. During card hardware reset, the common DW core calls the BlueField reset callback instead of toggling the generic `RST_N` register.

## Dependencies

The file depends on ARM SMCCC firmware calls, bitfield helpers, MMC types, platform device registration, runtime PM declarations from the common DW MMC platform layer, and `dw_mmc.h` register accessors.

## Integration Points

This is a thin extension over `dw_mmc.c` and `dw_mmc-pltfm.c`. It does not allocate private state; all integration occurs through `struct dw_mci_drv_data` callbacks and the platform driver's OF match table.

## Risks

Reset depends on firmware implementing the BlueField SMC ID and returning zero in `res.a0`; a firmware mismatch leaves reset ineffective. The hard-coded sample/drive values are unconditional, so future BlueField variants needing timing-specific values would require a new compatible or data path.

## Test and Build Signals

Build requires ARM SMCCC support and the DW MMC core/platform objects. Runtime signals include successful binding to the BlueField compatible, UHS_REG_EXT updates during `set_ios`, and absence of `"RST_N failed"` messages during hardware reset.
