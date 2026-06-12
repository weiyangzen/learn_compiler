# Research: sources/linux/drivers/usb/host/ehci-orion.c

## Purpose
`ehci-orion.c` is the Marvell Orion/Armada/AC5 EHCI platform driver. It handles Orion-specific USB PHY register programming, MBUS DRAM remap windows, optional clock gating, SoC-specific DMA masks, and a reset hook that applies Armada 3700 SBUS burst configuration after EHCI reset.

## Important APIs/Data Structures
- `struct orion_ehci_hcd` stores an optional clock in EHCI private data.
- `orion_usb_phy_v1_setup()` performs the legacy Orion PHY guideline sequence: interrupt clear/mask, controller reset, IPG and PHY tuning, run-stop/reset, and host-mode setup.
- `ehci_orion_conf_mbus_windows()` programs up to four MBUS windows from `mv_mbus_dram_info()`.
- `ehci_orion_drv_reset()` calls `ehci_setup()` and applies `USB_SBUSCFG_DEF_VAL` for `"marvell,armada-3700-ehci"`.
- OF match data selects `dma_mask_orion` or `dma_mask_ac5`.

## Control Flow
Module init initializes the EHCI driver with Orion overrides and registers the platform driver. Probe gets IRQ, configures coherent DMA mask from OF match data, maps MMIO, creates the HCD, sets `hcd->regs`, sets `ehci->caps = hcd->regs + 0x100`, marks the HCD as having a transaction translator, optionally enables a clock, programs MBUS windows if DRAM info is available, optionally performs legacy PHY setup based on platform data, then adds the HCD and enables wakeup. Remove removes the HCD, disables the optional clock, and releases the HCD.

## Dependencies
The file depends on platform resources, OF match data, Marvell MBUS APIs, common clock framework, DMA mask helpers, legacy `orion_ehci_data`, USB HCD core, and EHCI core helpers. Register offsets are local to Orion EHCI and not generic EHCI offsets.

## Integration Points
OF compatibles include `"marvell,orion-ehci"`, `"marvell,armada-3700-ehci"`, and `"marvell,ac5-ehci"`. Legacy non-DT platforms can pass `orion_ehci_data` with PHY version. The driver integrates with EHCI through `extra_priv_size`, a custom reset override, `hcd->has_tt = 1`, and the capability base at MMIO + `0x100`.

## Risks
OF match data is dereferenced as a DMA mask pointer; a compatible without `.data` would break probe. Legacy PHY setup contains busy-wait reset loops without explicit timeout. MBUS window setup assumes up to four chip-select windows. The driver mixes DT and legacy paths: DT skips legacy PHY tuning, while non-DT depends on platform data being valid.

## Test/Build Signals
Build signals include Marvell MBUS support, OF, clock, DMA mapping, and EHCI core. Runtime validation includes correct DMA mask selection for AC5 34-bit memory, root hub enumeration, no probe `"init ... fail"` logs, stable operation after controller reset, and Armada 3700 tests confirming `USB_SBUSCFG` is restored after EHCI reset.
