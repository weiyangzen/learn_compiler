# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_cnxk_pf.c

## Purpose

This file provides CNXK physical-function hardware support for the Octeon EP NIC driver. It parallels the CN9K PF backend but uses CNXK register definitions and includes CNXK-specific queue setup, watermark handling, reset behavior, interrupt layout, and control-mailbox address calculation.

## Important APIs and Data Structures

- `octep_device_setup_cnxk_pf()` is the exported setup entry for CNXK PF devices.
- `cnxk_non_ioq_msix_names` names CNXK non-IOQ interrupt vectors, including OEI vectors and an IOQ entry.
- `octep_init_config_cnxk_pf()` reads PF/VF ring capabilities and sets default IQ/OQ/MSI-X/control-mailbox configuration.
- `octep_setup_iq_regs_cnxk_pf()` and `octep_setup_oq_regs_cnxk_pf()` program CNXK queue CSRs.
- `octep_setup_oq_regs_cnxk_pf()` additionally programs output watermark and verifies output descriptor base address writes with retry and timeout.
- Hardware ops for interrupts, reset, reinit, queue enable/disable, queue reset, read-index update, mailbox setup, and register dumps are installed into `oct->hw_ops`.

## Control Flow

Setup assigns the CNXK callback table, configures PCI window register pointers, reads the PCIe port, initializes config from CNXK CSRs, maps PF rings, and writes firmware status as running through the PCI window. IQ setup waits for idle, enables 64-byte instruction format and endian/read-size flags, writes ring base/size, and stores doorbell/count register pointers. OQ setup waits for idle, writes watermark, ring base and size, verifies the base address, configures packet buffer size, interrupt coalescing, and final backpressure watermark. Interrupt paths read and clear CNXK RINT CSRs, schedule mailbox work or NAPI, and reset heartbeat miss count on OEI heartbeat events.

## Dependencies

The file depends on `octep_config.h`, `octep_main.h`, and CNXK register definitions in `octep_regs_cnxk_pf.h`. It uses PCI SR-IOV capability reads, jiffies-based timeouts, `usleep_range()`, `mdelay()`, NAPI, workqueues, CSR access helpers, and firmware status constants from the common driver.

## Integration Points

The main driver calls `octep_device_setup_cnxk_pf()` for CNXK PF device IDs. Its `hw_ops` callbacks are consumed by the common Octeon EP queue, interrupt, reset, mailbox, and diagnostic paths. The configured control-mailbox BAR memory address is later used by the control network protocol.

## Risks

The CNXK OQ base-address verification can return `-EFAULT` or `-EAGAIN`, so common setup must handle queue setup failure. Ring mapping depends on correct PCIe port and PF SRN readings. Soft reset writes chip-domain reset and restores the window mask after a fixed delay; incorrect sequencing can leave firmware status stale or window access broken. PF/VF mailbox polling only checks one mailbox interrupt register, unlike CN9K's two-register handling, so VF queue indexing assumptions are generation-specific.

## Test and Build Signals

Build signals include successful compilation against CNXK register macros. Runtime signals include device setup logs for `SDP_EPF_RINFO`, `SDP_MAC_PF_RING_CTL`, PCIe port and ring counts, successful queue setup without OQ base-address retry exhaustion, IOQ NAPI scheduling, OEI mailbox/heartbeat handling, and register dumps showing CNXK CSR values.
