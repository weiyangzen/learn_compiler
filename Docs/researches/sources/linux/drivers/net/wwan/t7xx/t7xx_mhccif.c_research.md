# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_mhccif.c

## Purpose
This file implements the MHCCIF host/device software interrupt interface for t7xx. It provides register helpers, initializes the MHCCIF interrupt callback slots, handles threaded MHCCIF interrupts, clears interrupt status at both MHCCIF and PCIe MAC levels, and triggers host-to-device software interrupt channels.

## Important APIs/data structures
Public APIs are `t7xx_mhccif_read_sw_int_sts`, `t7xx_mhccif_mask_set`, `t7xx_mhccif_mask_clr`, `t7xx_mhccif_mask_get`, `t7xx_mhccif_init`, and `t7xx_mhccif_h2d_swint_trigger`. The file uses the `t7xx_pci_dev` base address block, completion objects `sleep_lock_acquire` and `pm_sr_ack`, and register constants from `t7xx_reg.h`.

## Control flow
`t7xx_mhccif_init` derives the MHCCIF register base from the PCIe translated register window and installs handler/thread callbacks for the `MHCCIF_INT` slot. The hard IRQ handler only wakes the thread. The thread disables selected low-power ASPM paths, reads software interrupt status, forwards modem-related interrupts to `t7xx_pci_mhccif_isr`, acknowledges level-2 and level-1 interrupt state, completes sleep-lock or suspend/resume acknowledgments, restores low-power enables when status is clear, and re-enables the MHCCIF interrupt.

## Dependencies
The file depends on MMIO accessors, completions, threaded IRQ conventions, `t7xx_modem_ops.c` for modem interrupt processing, `t7xx_pcie_mac.c` for PCIe interrupt masking/status, and register definitions in `t7xx_reg.h`.

## Integration points
MHCCIF is the interrupt bridge between PCIe device events and the t7xx modem FSM. It also carries host-to-device channel notifications for exception ACK, clear queue ACK, deep-sleep lock, suspend/resume, and device reset.

## Risks
Interrupt clearing order matters: level-2 MHCCIF status is acknowledged before PCIe level-1 status. Missing the readback after ACK can leave writes unordered. Incorrect masks can lose modem exception, port enumeration, or PM acknowledgments. Low-power toggling around the ISR thread is timing-sensitive.

## Test/build signals
Build signals include successful references from PCI and modem code. Runtime signals include visible port enumeration interrupts, working suspend/resume acknowledgments, deep-sleep lock completion without timeout, and no interrupt storms after status clearing.
