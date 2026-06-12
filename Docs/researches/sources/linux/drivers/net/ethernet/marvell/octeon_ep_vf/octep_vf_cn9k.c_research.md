# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_cn9k.c

## Purpose
This file provides CN9K-family VF hardware operations for the Octeon EP VF driver. It programs input/output queue registers, mailbox registers, interrupt handling, queue enable/disable, register reset/reinit, read-index updates, and debug register dumps for CN93/CN98/CNF95N VFs.

## Important APIs/Data Structures
The exported entry point is `octep_vf_device_setup_cn93()`, which fills `struct octep_vf_hw_ops`. Internal functions include queue register dump/reset helpers, `octep_vf_init_config_cn93_vf()`, `octep_vf_setup_iq_regs_cn93()`, `octep_vf_setup_oq_regs_cn93()`, `octep_vf_setup_mbox_regs_cn93()`, interrupt handlers, queue enable/disable helpers, and `octep_vf_update_iq_read_index_cn93()`.

## Control Flow
Device setup initializes VF config defaults and installs callbacks. During `ndo_open`, generic VF code calls reset, queue setup, queue enable, and interrupt enable callbacks. IOQ interrupts are acknowledged by chip code and schedule NAPI. Mailbox interrupts schedule `octep_vf_mbox_work()`. Completion polling calls the CN9K read-index updater to determine consumed TX descriptors.

## Dependencies
The file depends on `octep_vf_regs_cn9k.h`, `octep_vf_config.h`, and `octep_vf_main.h`, plus Linux PCI/netdevice/etherdevice APIs. It uses MMIO helpers from `octep_vf_main.h`.

## Integration Points
It is linked by the VF Makefile and selected by `octep_vf_device_setup()` based on CN9K-family PCI IDs. Its register pointers are consumed by VF TX/RX queue code and by generic NAPI/interrupt paths. Mailbox register setup is consumed by `octep_vf_mbox.c`.

## Risks
Register programming must match CN9K VF hardware. Queue count, descriptor size, interrupt threshold, and mailbox register pointer setup must agree with PF ring assignment. Interrupt handlers must acknowledge hardware before NAPI scheduling to avoid interrupt storms or lost events.

## Test/Build Signals
Build signal is successful compile/link of the VF driver with CN9K register definitions. Runtime signals include successful CN93/CN98 VF probe, valid queue register dumps, TX/RX traffic, mailbox version negotiation, MSI-X interrupts, and clean open/stop cycles.
