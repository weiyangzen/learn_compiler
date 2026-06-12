# Research: sources/linux/drivers/ntb/hw/idt/ntb_hw_idt.c

## Purpose
`ntb_hw_idt.c` implements the PCI driver and NTB bus provider for IDT 89HPES PCIe switch NT functions. It binds supported IDT PCI devices, validates the firmware/EEPROM BAR setup, maps BAR0 as NT configuration space, discovers active peer NT ports, exposes NTB operations for links, memory windows, doorbells, and messages, and registers ancillary debugfs and hwmon interfaces.

## Important APIs/Data Structures
The main exported integration object is `idt_ntb_ops`, a `struct ntb_dev_ops` instance wired into `ntb_register_device()`. Core private state is `struct idt_ntb_dev` from the header, with `peers`, memory-window arrays, MMIO pointers, spinlocks for shared register windows, and debugfs state.

Static register descriptor tables are central: `ntdata_tbl` describes local NT BAR and message registers, `portdata_tbl` maps possible switch port IDs to global-space port registers, and `partdata_tbl` maps partition IDs to partition status and message routing registers. PCI ID table entries attach `struct idt_89hpes_cfg` model descriptors that list valid NT-capable ports for each switch SKU.

Important local APIs include `idt_nt_read()`/`idt_nt_write()` for BAR0 configuration-space MMIO, `idt_sw_read()`/`idt_sw_write()` for global-address-space accesses through GASA registers, `idt_scan_ports()`, `idt_scan_mws()`, `idt_ntb_peer_mw_set_trans()`, doorbell/message callbacks, `idt_thread_isr()`, and `idt_pci_probe()`/`idt_pci_remove()`.

## Control Flow
Probe starts in `idt_pci_probe()`: it checks that BAR0 maps configuration space, allocates `idt_ntb_dev`, initializes PCI resources and BAR0 mapping, scans peers, initializes link events, scans memory windows, initializes message and hwmon support, enables interrupts, registers the NTB device, and creates debugfs.

Link handling uses local mapping table state plus switch global events. `idt_ntb_local_link_enable()` enables completion translation, writes the local partition mapping-table entry, then pulses a global signal. `idt_ntb_link_is_up()` first verifies local bus mastering, completion translation, and mapping-table validity, then checks each peer's PCIe link, bus mastering, completion translation, and mapping table entry.

Memory-window setup is discovered from BAR setup registers. `idt_scan_mws()` turns direct, LUT12, and LUT24 BAR modes into `struct idt_mw_cfg` entries. Translation setup either writes direct BAR target partition/base/limit registers or programs one LUT entry under `lut_lock`.

Interrupt flow is threaded only. `idt_init_isr()` allocates one MSI or INTx vector and unmasks message, doorbell, and switch-event bits. `idt_thread_isr()` reads `IDT_NT_NTINTSTS`, dispatches message, doorbell, and switch-event handlers, and notifies the NTB core through `ntb_msg_event()`, `ntb_db_event()`, or `ntb_link_event()`.

## Dependencies
This file depends on Linux PCI, NTB core, interrupt, debugfs, hwmon, AER, MMIO, DMA mask, spinlock, and mutex APIs. It depends heavily on register definitions, field macros, constants, and private structs in `ntb_hw_idt.h`. It assumes IDT switch configuration has already been provisioned by firmware/EEPROM, especially BAR0 config-space mapping and memory-window BAR modes.

## Integration Points
The PCI subsystem binds via `idt_pci_driver` and `idt_pci_tbl`. The NTB core consumes `idt_ntb_ops`. NTB clients interact through the standard link, memory-window, doorbell, and message callbacks. Debugging is exposed through `debugfs` under the module directory with an `info:<pci_name>` file. Temperature readings are exposed as hwmon attributes such as `temp1_input`, `temp1_lowest`, `temp1_highest`, and `temp1_offset`.

## Risks
Peer discovery failure is logged but ignored in probe because `idt_scan_ports(ndev)` is explicitly cast to void; if no peers are active, later initialization can proceed with `peer_cnt == 0`. Global-space access serializes through GASA and must remain locked because every global read/write uses shared address/data registers. Doorbell/message IRQ semantics are edge-like and shared, so uncleared client state can cause repeated or ambiguous event notifications. Memory-window correctness depends on firmware BAR setup and on clients respecting alignment and size constraints. Debugfs message printing indexes `ndev->peers[src]` after defaulting unknown source to zero, which assumes at least one peer.

## Test/Build Signals
Build coverage comes from enabling `CONFIG_NTB_IDT` in the surrounding IDT Kconfig/Makefile context, although those files are outside this work item. Runtime success signals include `IDT NTB device is ready`, successful `ntb_register_device()`, populated debugfs information, hwmon registration logs, and working NTB client link/db/msg callbacks. Negative probe/build signals include BAR0 setup validation errors, failed IRQ allocation, failed memory-window scanning, or `No active peer found` warnings during port scan.
