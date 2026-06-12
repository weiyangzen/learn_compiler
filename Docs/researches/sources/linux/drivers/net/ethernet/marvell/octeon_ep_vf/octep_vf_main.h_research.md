# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_main.h

## Purpose
This header defines the central VF driver state and hardware abstraction. It provides supported VF PCI IDs, queue and interrupt limits, MMIO helpers, chip operation callbacks, mailbox state, link/stat/firmware structures, and the primary `struct octep_vf_device`.

## Important APIs/Data Structures
Key structures are `struct octep_vf_device`, `struct octep_vf_hw_ops`, `struct octep_vf_mbox`, `struct octep_vf_mbox_data`, `struct octep_vf_ioq_vector`, `struct octep_vf_iface_link_info`, `struct octep_vf_iface_rxtx_stats`, and `struct octep_vf_fw_info`. Macros provide CSR access, revision extraction, queue-space arithmetic, capabilities, and link mode bits. Prototypes expose device setup, queue setup/free/processing, chip setup, ethtool setup, mailbox work, and mailbox-backed stats/link helpers.

## Control Flow
The header defines dispatch relationships. `octep_vf_device_setup()` fills `hw_ops`, then main open/stop and queue setup paths call those callbacks. `struct octep_vf_ioq_vector` connects each IQ/OQ pair to a NAPI context and IRQ handler. Mailbox work uses `struct octep_vf_mbox_wk` to return from interrupt context into workqueue processing.

## Dependencies
It includes `octep_vf_tx.h`, `octep_vf_rx.h`, and `octep_vf_mbox.h`, which define queue descriptor and mailbox ABI types. It assumes Linux netdevice, PCI, DMA, workqueue, mutex, and MMIO types from including C files.

## Integration Points
Every VF source file uses this header. Chip-specific files fill `struct octep_vf_hw_ops`; main uses `struct octep_vf_device` as netdev private data; mailbox code uses `struct octep_vf_mbox`; ethtool reads link, stats, and config fields.

## Risks
The header is a high-coupling boundary. Any change to `struct octep_vf_device`, mailbox fields, or callback signatures affects most VF objects. Queue-space macros assume power-of-two ring sizes. CSR macros assume BAR0 is mapped and valid. Comments describing the mailbox as "to talk to VFs" are inherited from PF style and can confuse ownership in VF context.

## Test/Build Signals
Compile-time signals are successful inclusion by all VF sources and no unresolved callback prototypes. Runtime validation is indirect through probe, hardware setup callback installation, mailbox command success, and queue/NAPI operation.
