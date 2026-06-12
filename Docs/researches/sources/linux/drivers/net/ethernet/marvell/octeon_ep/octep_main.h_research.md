# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_main.h

## Purpose
This header defines the central PF driver contract shared by the Octeon EP PF source files. It names supported PCI IDs, queue and interrupt limits, MMIO layout, hardware operation callbacks, PF/VF mailbox state, link state, VF metadata, and the primary `struct octep_device`.

## Important APIs/Data Structures
Core structures are `struct octep_device`, `struct octep_hw_ops`, `struct octep_ioq_vector`, `struct octep_mbox`, `struct octep_pfvf_info`, `struct octep_iface_link_info`, `struct octep_mmio`, and `struct octep_pci_win_regs`. It provides CSR helpers `octep_read_csr*()` and `octep_write_csr*()`, windowed register helpers `OCTEP_PCI_WIN_READ()` and `OCTEP_PCI_WIN_WRITE()`, revision helpers, and prototypes for queue setup/free, packet processing, chip setup, device setup, and ethtool setup.

## Control Flow
The header does not execute control flow directly, but it defines the dispatch table used by runtime paths. `octep_device_setup()` fills `struct octep_hw_ops`; open/stop paths call those callbacks for queue reset, register setup, queue enable/disable, interrupt enable/disable, and register dumps. NAPI uses `struct octep_ioq_vector` to connect one IQ, one OQ, and one `napi_struct`.

## Dependencies
It includes `octep_tx.h`, `octep_rx.h`, and `octep_ctrl_mbox.h`, so consumers inherit TX/RX descriptor and control mailbox types. It also assumes Linux networking, PCI, DMA, workqueue, timer, waitqueue, and MMIO APIs from including C files.

## Integration Points
`struct octep_device` is the private data behind the PF netdev and is shared across main, RX, TX, PF/VF mailbox, ethtool, control mailbox, and chip-specific register files. `octep_hw_ops` is the abstraction boundary between generic PF logic and CN9K/CNXK register programming. VF administration fields connect `ndo_set_vf_mac()`, SR-IOV configuration, and PF/VF mailbox responses.

## Risks
The header is broad and tightly coupled: changes to `struct octep_device` or callback signatures affect most PF implementation files. Queue limit constants, mailbox array indexing, and `IQ_INSTR_SPACE()` arithmetic rely on power-of-two ring sizes. CSR macros assume BAR0 mapping is valid and do not include null checks. Windowed register helpers issue MMIO operations directly and must be used with correctly initialized PCI window registers.

## Test/Build Signals
Compile-time signals include successful inclusion by all PF C files and compatibility with TX/RX/control mailbox types. Runtime validation is indirect: probe must populate fields before open, chip setup must fill every used callback, and queue/NAPI/mailbox operations must not dereference unset pointers.
