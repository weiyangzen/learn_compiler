# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_cnxk.c

## Purpose
This file implements CNXK-family VF hardware operations for the Octeon EP VF driver. It handles CN10K-style VF register programming for IO queues, mailbox, interrupts, queue lifecycle, read-index updates, and register dumps.

## Important APIs/Data Structures
The exported entry point is `octep_vf_device_setup_cnxk()`, which populates `struct octep_vf_hw_ops`. Internal APIs mirror the CN9K file with CNXK-specific names: queue dump/reset, `octep_vf_init_config_cnxk_vf()`, IQ/OQ register setup, mailbox register setup, interrupt handlers, reinit, enable/disable queue operations, and `octep_vf_update_iq_read_index_cnxk()`.

## Control Flow
`octep_vf_device_setup()` chooses this file for CN10KA/CNF10KA/CNF10KB/CN10KB VF PCI IDs. Generic open/stop paths invoke the installed callbacks to reset, program, enable, disable, and reinitialize queues and interrupts. IOQ interrupts flow through the generic request_irq handler into the CNXK callback, which schedules NAPI. Mailbox interrupts schedule VF mailbox work.

## Dependencies
It depends on CNXK VF register definitions in `octep_vf_regs_cnxk.h`, VF config/main headers, and Linux PCI/netdevice APIs. It uses generic VF CSR helpers to access BAR0.

## Integration Points
The file is linked into `octeon_ep_vf.o` by the VF Makefile. It supplies the hardware-specific side of generic VF TX/RX allocation and packet processing. Its mailbox register pointers are the transport used by `octep_vf_mbox_send_cmd()`.

## Risks
CNXK differs from CN9K in register offsets and queue features, so accidental sharing of constants can misprogram rings. OQ watermark/interrupt behavior must match the PF's ring assignment. A wrong read-index calculation would leak TX buffers or free in-flight SKBs.

## Test/Build Signals
Build signal is successful compilation with CNXK register headers. Runtime signals include CN10K VF probe, mailbox negotiation, enabled MSI-X IOQ interrupts, TX/RX queue operation, no DMA or NAPI stalls, and clean register reinitialization after stop/start.
