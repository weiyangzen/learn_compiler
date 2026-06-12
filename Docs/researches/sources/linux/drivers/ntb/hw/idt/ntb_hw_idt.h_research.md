# Research: sources/linux/drivers/ntb/hw/idt/ntb_hw_idt.h

## Purpose
`ntb_hw_idt.h` is the private register and data-model contract for the IDT PCIe switch NTB driver. It defines supported device IDs, NT-function and switch global register offsets, bit-field masks, helper macros, resource limits, temperature encoding limits, and the private structs used by `ntb_hw_idt.c`.

## Important APIs/Data Structures
`IDT_PCI_DEVICE_IDS()` builds `struct pci_device_id` entries for IDT bridge-class devices and attaches driver-private model data. Register definitions cover local NT configuration space, global switch/port/partition space, switch events, doorbells, messages, BAR translation registers, mapping tables, lookup tables, and temperature sensor registers.

Core structures include `struct idt_89hpes_cfg` for switch model port lists, `struct idt_mw_cfg` for discovered memory windows, `struct idt_ntb_peer` for peer port and partition metadata, and `struct idt_ntb_dev` for the local NTB device. Descriptor structs `idt_ntb_bar`, `idt_ntb_msg`, `idt_ntb_regs`, `idt_ntb_port`, and `idt_ntb_part` make the C implementation table-driven.

Field helpers `GET_FIELD`, `SET_FIELD`, and `IS_FLD_SET` abstract mask/shift operations using the naming convention `IDT_<field>_MASK` and `IDT_<field>_FLD`.

## Control Flow
The header itself has no executable flow, but it shapes the driver's flow. Probe uses device IDs and model configs. Port scan uses port/partition status field definitions. Link enable/disable uses NT control, mapping-table, and global signal definitions. Memory-window setup uses BAR setup, limit, translated-base, LUT offset, and LUT data definitions. Doorbell/message APIs use masks and message register descriptors. Temperature sysfs uses the temp register fields and min/max constants.

## Dependencies
The header includes Linux type, PCI, interrupt, spinlock, mutex, and NTB headers because private structs contain kernel types such as `struct ntb_dev`, `spinlock_t`, `struct mutex`, `struct pci_dev`, and `struct dentry`. It also depends on PCI vendor/device ID conventions.

## Integration Points
`ntb_hw_idt.c` is the direct consumer of all definitions. The PCI ID macros integrate with the PCI core through `MODULE_DEVICE_TABLE`. `struct idt_ntb_dev` embeds `struct ntb_dev`, making `to_ndev_ntb()` the conversion used by NTB callbacks. Temperature constants integrate with hwmon sysfs conversion code, and register masks integrate with the debugfs reporter.

## Risks
Register offsets and bit masks are hardware contract values; incorrect edits can silently corrupt switch configuration. `struct idt_89hpes_cfg` uses a flexible array member for port IDs, so initializer sizes must match `port_cnt`. The helper macros rely on exact naming conventions and unsigned 32-bit fields. Resource limits such as `IDT_MAX_NR_MWS`, `IDT_MAX_NR_PEERS`, and `IDT_MTBL_ENTRY_CNT` must remain consistent with implementation assumptions.

## Test/Build Signals
The primary signal is successful compilation of `ntb_hw_idt.c` against this header. Runtime signals include correct peer enumeration, memory-window counts matching BAR setup, valid debugfs register dumps, and hwmon readings. Build failures around missing `IDT_*_MASK`, struct fields, or PCI ID macros would usually indicate header/implementation drift.
