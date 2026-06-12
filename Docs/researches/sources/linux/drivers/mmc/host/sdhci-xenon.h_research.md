# Research: sources/linux/drivers/mmc/host/sdhci-xenon.h

## Purpose
`sdhci-xenon.h` is the shared private header for the Marvell Xenon SDHC driver and its PHY support file. It defines Xenon vendor register offsets, bit fields, timing constants, hardware variant IDs, the per-host private state, and the PHY helper prototypes used across `sdhci-xenon.c` and `sdhci-xenon-phy.c`.

## Important APIs/data structures
Key register definitions cover system configuration and operation control (`XENON_SYS_CFG_INFO`, `XENON_SYS_OP_CTRL`, `XENON_SYS_EXT_OP_CTRL`), tuning (`XENON_SLOT_OP_STATUS_CTRL`, tuning count and step masks), eMMC strobe control (`XENON_SLOT_EMMC_CTRL`), retuning (`XENON_SLOT_RETUNING_REQ_CTRL`), DLL status/current delay, default clock values, and Xenon-specific HS200/HS400 mode-select values.

`enum xenon_variant` identifies supported hardware families: Armada 3700, AP806, AP807, CP110, and AC5. `struct xenon_priv` stores tuning count, SDHC index, card type during initialization, cached IOS values for PHY adjustment, optional AXI clock, PHY type and parameters, PHY register table pointer, restore-needed flag, and hardware variant.

The public cross-file API consists of `xenon_phy_adj()`, `xenon_phy_parse_params()`, and `xenon_soc_pad_ctrl()`.

## Control flow
This header has no executable control flow. Its definitions drive the control flow in the C files: probe stores `enum xenon_variant` in `xenon_priv`, parameter parsing fills `sdhc_id` and `tuning_count`, reset/probe paths write system operation registers, IOS changes compare cached bus width/timing/clock fields, PHY parsing stores `phy_params` and `emmc_phy_regs`, and suspend/resume uses `restore_needed` to decide whether SDHC vendor state must be restored.

## Dependencies
The header assumes surrounding C files include the kernel definitions for `BIT()`, `struct clk`, `struct device`, `struct sdhci_host`, and `struct mmc_ios`. It is included by both Xenon C files after their Linux and SDHCI platform includes.

## Integration points
`sdhci-xenon.c` owns controller-level use of the register definitions and `struct xenon_priv`. `sdhci-xenon-phy.c` owns PHY-related fields, SoC pad control, and PHY adjustment. The shared constants provide a single contract for slot enablement, idle clock behavior, tuning setup, retuning suppression, HS400/HS200 mode values, DLL lock checks, and SDIO card-insert indication.

## Risks
Because `struct xenon_priv` is shared across controller and PHY code, stale cached IOS fields or incorrectly initialized PHY pointers can suppress required PHY reconfiguration. Register bit definitions are vendor-specific and used in reset, PM, tuning, and SDIO IRQ paths, so incorrect offsets would cause broad behavioral failures. The header stores `phy_params` as `void *`, so type safety depends on disciplined use in `sdhci-xenon-phy.c`.

## Test/build signals
Compile both Xenon C files together to validate declarations, struct layout use, and prototype consistency. Runtime validation is indirect: probe should populate `xenon_priv`, slot enablement and tuning registers should be programmed correctly, PHY adjustment should update cached IOS state, and suspend/resume should honor `restore_needed` without losing controller vendor state.
