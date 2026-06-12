# Research: sources/linux/drivers/ata/sata_vsc.c

## Purpose

`sata_vsc.c` supports the Vitesse VSC7174 and Intel 31244 DPA-mode SATA controllers. It adapts the controller's custom per-port MMIO layout and nonstandard interrupt model to libata while still reusing generic BMDMA data movement.

## Important APIs And Data Structures

- `vsc_sata_ops` overrides lost-interrupt handling, taskfile load/read, freeze/thaw, and SCR access while inheriting generic BMDMA operations.
- `vsc_sata_tf_load()` updates a separate interrupt mask when `ATA_NIEN` changes because the controller does not use `ctl` in the standard way.
- `vsc_freeze()`, `vsc_thaw()`, and `vsc_intr_mask_update()` directly program the per-port interrupt mask bytes.
- `vsc_error_intr()` classifies port-level error bits into freeze versus abort behavior.
- `vsc_port_intr()` combines error-path dispatch with `ata_bmdma_port_intr()` for normal completions.
- `vsc_sata_setup_port()` wires all port-relative taskfile, DMA, and SCR offsets and clears the upload descriptor/data buffer registers.

## Control Flow

1. `vsc_sata_init_one()` allocates a four-port host, enables the device, checks BAR0 availability, maps MMIO space, assigns each port a base offset of `(i + 1) * 0x200`, enforces a 32-bit DMA mask, patches a bad default cache-line size, optionally enables MSI, configures per-port LED mode, and activates the host.
2. Runtime SCR operations go through simple MMIO reads/writes in `vsc_sata_scr_read()` and `vsc_sata_scr_write()`.
3. Commands use inherited BMDMA flow, but taskfile writes/readbacks are performed through the controller-specific 16-bit/8-bit mixed register layout.
4. `vsc_sata_interrupt()` reads the global status register, splits it into four 8-bit port statuses, and hands each active one to `vsc_port_intr()`.
5. Port errors either freeze or abort the libata port depending on whether the hardware reported PHY/media-type changes versus normal error bits.

## Dependencies

- Depends on PCI, libata BMDMA helpers, and optional MSI support.
- Uses a 32-bit DMA mask intentionally because the controller's 64-bit support is described as poor.
- Relies on the controller's DPA-mode MMIO register map rather than standard PCI IDE BAR layout.

## Integration Points

- Integrated as a 4-port PCI SATA host for two vendor IDs that share the same interface.
- The file intentionally disables the standard libata lost-interrupt hook, so its IRQ path is the authoritative completion model.
- LED behavior is configured through PCI config register `0x98`, affecting board-visible activity indicators.

## Risks

- Interrupt semantics are custom; using generic lost-interrupt assumptions would be wrong.
- The controller's poor 64-bit DMA support means future attempts to widen DMA capability would need hardware-specific validation.
- Per-port mask bytes and mixed-width taskfile accesses are easy to break with broad libata refactors.

## Test/Build Signals

- Built as a PCI SATA driver in `drivers/ata`.
- Useful runtime coverage includes MSI and INTx interrupt paths, DMA I/O, error/PHY-change handling, and verifying all four ports enumerate correctly.
- Bring-up logs around cache-line adjustment or MSI enablement provide extra evidence that hardware quirks were applied.
