# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/cn23xx_pf_device.c

## Purpose
This file provides CN23XX physical-function hardware support for LiquidIO. It maps BARs, resets the chip, programs global input/output queues, configures SR-IOV ring ownership, handles PF interrupts and PF/VF mailboxes, exposes VF management helpers, and installs CN23XX PF operations into `octeon_device->fn_list`.

## Important APIs/Data Structures
- `struct octeon_cn23xx_pf` stores PF interrupt register pointers, interrupt mask, and the active `octeon_config`.
- `setup_cn23xx_octeon_pf_device()` is the main exported setup entry.
- Exported helpers include `cn23xx_pf_get_oq_ticks()`, `cn23xx_sriov_config()`, `cn23xx_fw_loaded()`, `cn23xx_tell_vf_its_macaddr_changed()`, and `cn23xx_get_vf_stats()`.
- Key internal flows cover `cn23xx_pf_soft_reset()`, global MAC/input/output setup, IQ/OQ register setup, mailbox setup/free, interrupt enable/disable, BAR1 index operations, PF number discovery, and read-index updates.

## Control Flow
- `setup_cn23xx_octeon_pf_device()` verifies BAR0/BAR1 assignment, maps both BARs, discovers the PF number, computes SR-IOV ring layout, writes MAC credit state, fills `fn_list`, maps register pointers, and records the coprocessor clock rate.
- Device initialization later calls `setup_device_regs`, which enables PCIe error reporting, programs MAC RINFO for PF/VF ring ownership, resets PF IO queues, configures input/output queue global settings, sets window timeout, and raises the input jabber limit for large VXLAN TSO packets.
- Per-queue setup programs IQ/OQ base DMA addresses, sizes, doorbell/count register pointers, interrupt thresholds, and MSI-X count interrupt behavior.
- Interrupt handling reads the PF summary register, reports error bits, processes VF mailbox interrupts, records packet/DMA interrupt status, and clears the summary bits.
- VF management uses PF/VF mailbox commands to notify MAC changes or request VF stats and waits for asynchronous callback completion.

## Dependencies
- LiquidIO core structures and helpers from `octeon_device`, IQ/DROQ, response manager, mailbox, and main LiquidIO headers.
- CN23XX PF register macros from `cn23xx_pf_regs.h`.
- PCI config-space access, BAR mapping helpers, MMIO CSR helpers, workqueues, atomics, timers, and SR-IOV conditional compilation through `CONFIG_PCI_IOV`.

## Integration Points
- The LiquidIO core calls the function pointers installed in `oct->fn_list` for reset, queue setup, interrupt handling, BAR1 windows, queue enable/disable, mailbox setup, and read-index maintenance.
- SR-IOV state in `oct->sriov_info` is populated here and consumed by VF allocation, PF mailbox routing, and queue numbering.
- PF/VF mailbox commands integrate with `octeon_mailbox` to coordinate VF activation, MAC address changes, FLR requests, and VF stats.

## Risks
- Queue numbering is offset by `pf_srn`; mixing absolute hardware queue numbers and PF-local queue indices is a major source of off-by-offset bugs.
- Reset loops poll hardware bits with bounded counters; timeout paths must leave the device in a diagnosable state.
- PF number fallback relies on firmware-written register state when PCI extended config space is inaccessible.
- Mailbox setup has different behavior for CN23XX revisions before and after pass 1.1, including polling versus interrupt processing.
- VF stats retrieval waits synchronously on an asynchronous mailbox callback and cancels queue zero on timeout.

## Test/Build Signals
- Build signals require `CONFIG_LIQUIDIO_CORE` and the PF module path to resolve exported setup and VF-management symbols.
- Runtime signals include successful BAR mapping, PF number discovery, SR-IOV ring layout logging, firmware-loaded detection, IQ/OQ enablement, PF summary interrupt handling, MSI-X packet interrupts, and VF mailbox traffic.
