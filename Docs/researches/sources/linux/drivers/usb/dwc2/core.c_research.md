# Research: sources/linux/drivers/usb/dwc2/core.c

## Purpose
`core.c` implements common DesignWare HS OTG controller routines shared by DWC2 host and gadget modes. It handles global register backup/restore, partial power-down and hibernation dispatch, soft reset, forced mode selection, active clock gating, register dumps, FIFO flushes, global interrupt enable/disable, controller capability checks, wait helpers, and PHY initialization.

## Important APIs/Data Structures
- Power-management APIs: `dwc2_backup_global_registers`, `dwc2_restore_global_registers`, `dwc2_enter_partial_power_down`, `dwc2_exit_partial_power_down`, `dwc2_enter_hibernation`, `dwc2_exit_hibernation`, and `dwc2_hib_restore_common`.
- Reset/mode APIs: `dwc2_core_reset`, `dwc2_force_mode`, `dwc2_force_dr_mode`.
- Register/FIFO APIs: `dwc2_dump_host_registers`, `dwc2_dump_global_registers`, `dwc2_flush_tx_fifo`, `dwc2_flush_rx_fifo`, `dwc2_enable_global_interrupts`, `dwc2_disable_global_interrupts`.
- Capability/polling APIs: `dwc2_is_controller_alive`, `dwc2_hw_is_otg`, `dwc2_hw_is_host`, `dwc2_hw_is_device`, `dwc2_hsotg_wait_bit_set`, and `dwc2_hsotg_wait_bit_clear`.
- PHY APIs: `dwc2_init_fs_ls_pclk_sel` and `dwc2_phy_init`.

## Control Flow
Global backup reads key registers into `hsotg->gr_backup` and marks them valid; restore refuses to proceed unless that valid bit is set, clears pending interrupts, and writes saved registers back. Partial power-down and hibernation functions dispatch to host or gadget helpers based on current or saved mode. `dwc2_core_reset` asserts a soft reset, waits for either reset clear or reset-done depending on core revision, clears gadget FIFO map, waits for AHB idle, and optionally waits for host mode after IDDIG debounce. PHY init selects FS or HS flows, may program `GUSBCFG`, reset after PHY parameter changes, program FS/LS clock selection, configure ULPI/UTMI details, and set turnaround timing for UTMI device mode.

## Dependencies
The file depends on register definitions and the `dwc2_hsotg` state from `core.h`/`hw.h`, host declarations from `hcd.h`, Linux delay, interrupt, DMA, USB, and I/O helpers. It calls host and gadget functions that may be real implementations or inline stubs depending on `CONFIG_USB_DWC2_*`.

## Integration Points
Platform probe and mode-switch paths use these routines to initialize hardware and control host/gadget state. PM suspend/resume paths depend on register backup and hibernation/partial-power logic. Host and gadget sub-drivers use FIFO flushes, frame clock setup, global interrupt gating, and capability checks. `dwc2_force_dr_mode` bridges platform `dr_mode` policy to controller force-mode bits.

## Risks
The code is sensitive to register ordering and delays. Soft reset behavior differs for core revisions before and after 4.20a. Mode forcing is valid only on OTG-capable hardware and warns if asked to force the opposite of fixed `dr_mode`. Hibernation restore polls `GINTSTS_RESTOREDONE` to avoid interrupt races. PHY selection can trigger resets, so callers must tolerate hardware state loss. Byte-swapped register access is handled in `core.h`, so direct `readl/writel` use must be deliberate.

## Test/Build Signals
Build with host-only, gadget-only, and dual-role configs to exercise real/stub dispatch. Runtime signals include successful core reset, absence of AHB idle/reset timeout warnings, correct mode after `dwc2_force_dr_mode`, working suspend/resume restore, valid FIFO flush completion, and PHY init logs matching selected FS/UTMI/ULPI parameters. `DEBUG` builds expose host/global register dumps.
