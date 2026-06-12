# Research: sources/linux/drivers/pci/hotplug/cpci_hotplug_pci.c

## Purpose
`cpci_hotplug_pci.c` provides the PCI configuration-space operations used by the CompactPCI hotplug core. It reads and writes the CompactPCI hot-swap capability CSR, controls the blue LED/attention state, and configures or removes PCI devices for hotplug slots.

## Important APIs/Data Structures
The file implements internal helpers declared in `cpci_hotplug.h`: `cpci_get_attention_status()`, `cpci_set_attention_status()`, `cpci_get_hs_csr()`, `cpci_check_and_clear_ins()`, `cpci_check_ext()`, `cpci_clear_ext()`, `cpci_led_on()`, `cpci_led_off()`, `cpci_configure_slot()`, and `cpci_unconfigure_slot()`. It uses `struct slot`, `PCI_CAP_ID_CHSWP`, `HS_CSR_*` bits, and PCI bus/device scanning APIs.

## Control Flow
CSR helpers first locate the CompactPCI hot-swap capability with `pci_bus_find_capability()`, then read or write the capability status/control word at capability offset plus two. INS and EXT bits are cleared by writing the CSR value back with the bit set. LED helpers set or clear `HS_CSR_LOO`.

Slot configuration locks PCI rescan/remove, obtains the device with `pci_get_slot()` or scans the slot if needed, records `slot->dev`, calls `pci_hp_add_bridge()` for bridges in the slot, assigns unassigned bridge resources, and adds devices to the bus. Slot unconfiguration locks PCI rescan/remove, removes every PCI function matching the slot number from the bus device list, drops the stored device reference, and clears `slot->dev`.

## Dependencies
The file depends on PCI config-space access, PCI hotplug bridge helpers, PCI resource assignment, PCI rescan/remove locking, and the shared CompactPCI slot structure.

## Integration Points
`cpci_hotplug_core.c` calls these helpers during insertion, extraction, disable, LED, and status operations. Board drivers do not call these internals directly according to the header comments.

## Risks
Missing hot-swap capability often returns success-like zero for status operations, so some hardware failures may be silent. Configuration assumes function zero as the slot anchor but scans all functions if lookup fails. Resource assignment uses the parent bridge and may fail indirectly if bridge resources are insufficient. Unconfigure removes all functions in the slot, so callers must ensure the physical slot is the intended target.

## Test/Build Signals
Build signals include compilation with CompactPCI core and PCI helpers. Runtime signals include correct CSR bit reads/writes, LED on/off behavior, `pci_scan_slot()` finding inserted devices, bridge resources assigned, devices added after insertion, and all slot functions removed after unconfigure.
