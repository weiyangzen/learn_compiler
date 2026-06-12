# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_cn9k_pf.c

## Purpose

This file provides CN93/CN98 physical-function hardware support for the Octeon EP NIC driver. It fills the device hardware-operations table with CN9K register programming routines for queue setup, reset, interrupts, PF/VF mailbox registers, firmware/control mailbox events, register dumps, and configuration discovery.

## Important APIs and Data Structures

- `octep_device_setup_cn93_pf()` is the exported setup entry for CN9K PF devices.
- `cn93_non_ioq_msix_names` names non-IOQ MSI-X vectors.
- `octep_init_config_cn93_pf()` reads ring, SR-IOV, MSI-X, and control-mailbox layout from CN9K CSRs into `struct octep_config`.
- `octep_setup_iq_regs_cn93_pf()` and `octep_setup_oq_regs_cn93_pf()` program input and output queue base, size, control, interrupt, and doorbell registers.
- `octep_enable_*`, `octep_disable_*`, and `octep_reset_io_queues_cn93_pf()` control queue lifecycle.
- Interrupt handlers cover PF/VF mailbox, OEI, input/output ring errors, VF ring errors, DMA, PP VF, misc, reserved, and IOQ/NAPI scheduling.
- `octep_update_iq_read_index_cn93_pf()` derives completed TX descriptors from hardware instruction counts.

## Control Flow

Device setup installs all CN9K-specific callbacks in `oct->hw_ops`, configures PCI window register pointers, reads the PCIe port, initializes configuration, maps rings to the PF, and for CN93 writes firmware status as running through the PCI window. Queue initialization waits for idle bits, writes DMA ring addresses and sizes, stores MMIO pointers used by TX/RX fast paths, and configures interrupt thresholds. Interrupt polling reads and clears hardware RINT registers, schedules PF/VF mailbox work, queues control mailbox work, resets heartbeat misses, or schedules NAPI for IOQ vectors.

## Dependencies

The file depends on `octep_config.h`, `octep_main.h`, and CN9K register definitions in `octep_regs_cn9k_pf.h`. It uses PCI SR-IOV config space, kernel MSI-X naming conventions, NAPI scheduling, workqueues, MMIO CSR helpers, and firmware status constants from the broader driver.

## Integration Points

The main driver selects this setup function for CN93 and CN98 PF device IDs. The filled `hw_ops` table is later used by queue allocation/start/stop, interrupt registration, reset/reinit, PF/VF mailbox setup, and debug register dumps. Control mailbox address setup feeds `octep_ctrl_net_init()` through `conf->ctrl_mbox_cfg.barmem_addr`.

## Risks

Many register writes use absolute queue numbers derived from `pf_ring_cfg.srn`; a wrong SRN or active ring count can program another function's queues. CN98 skips soft reset while CN93 performs core-domain reset and firmware-status workaround writes, so device-ID handling must remain precise. Busy-wait loops wait for queue idle or doorbell drain without explicit timeout in some paths. Interrupt masks use broad `-1ULL` enables for several non-IOQ sources, which requires handlers to clear all expected events reliably.

## Test and Build Signals

Build signals include successful compilation with CN9K register macros. Runtime signals include setup logs showing PCIe port and ring counts, queue start/stop without DMA faults, IOQ interrupts scheduling NAPI, PF/VF mailbox work executing, control mailbox events via OEI, heartbeat reset on OEI heartbeat, and useful register dumps during diagnostics.
