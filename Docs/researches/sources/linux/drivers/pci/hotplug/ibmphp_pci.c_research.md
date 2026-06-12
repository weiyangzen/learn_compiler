# Research: sources/linux/drivers/pci/hotplug/ibmphp_pci.c

## Purpose

This file configures and unconfigures PCI devices inserted through the IBM hotplug driver. It enumerates functions on a card, allocates BAR and bridge-window resources through the IBM resource manager, programs PCI config space, handles limited PCI-to-PCI bridge support, and frees resource records on removal.

## Important APIs/Data Structures

- `ibmphp_configure_card()` is the main hot-add entry point for a `struct pci_func` and physical slot number.
- `configure_device()` sizes and programs normal device BARs, assigns fallback IRQ routing, and enables memory, I/O, and bus-mastering.
- `configure_bridge()` sets primary/secondary/subordinate bus numbers, sizes bridge BARs, scans devices behind the bridge, allocates downstream windows, and programs bridge ranges.
- `scan_behind_bridge()` probes a secondary bus to total required I/O, memory, and prefetchable memory and records which downstream device numbers are populated.
- `ibmphp_unconfigure_card()` and helpers `unconfigure_boot_card()`, `unconfigure_boot_device()`, and `unconfigure_boot_bridge()` remove resource records for devices already present at boot or configured by this driver.
- `add_new_bus()` and `find_sec_number()` connect bridge configuration to the IBM resource and EBDA bus topology models.

## Control Flow

- `ibmphp_configure_card()` loops over possible PCI functions, reads vendor/header/class information, rejects VGA devices, and dispatches to normal-device or bridge configuration based on header type.
- Normal devices are configured by probing each BAR with all ones, deriving length, requesting an aligned resource with `ibmphp_check_resource()`, adding it with `ibmphp_add_resource()`, writing the selected address back, programming interrupt line/cache/latency/ROM, and enabling the device.
- Bridge configuration first assigns a secondary bus derived from the slot number and EBDA bus range. It configures any bridge BARs, scans behind the bridge, allocates downstream windows with bridge-specific alignment, creates or reuses a `struct bus_node`, writes I/O/MEM/PFMEM base and limit registers, enables the bridge, and recursively configures downstream devices.
- Removal reads current config-space BARs, uses the resource manager to find matching resource nodes by start address, removes one or more records for each BAR/window, and tears down `struct pci_func` chains.
- Error paths remove resources already allocated for the current function or bridge before returning.

## Dependencies

- Depends on IBM hotplug structs/constants from `ibmphp.h`, including `struct pci_func`, `struct resource_node`, `struct res_needed`, and IRQ/resource constants.
- Uses PCI config-space APIs through `ibmphp_pci_bus`, which is shared IBM driver state.
- Uses resource-manager APIs from `ibmphp_res.c`: `ibmphp_check_resource()`, `ibmphp_add_resource()`, `ibmphp_remove_resource()`, `ibmphp_add_pfmem_from_mem()`, `ibmphp_find_res_bus()`, `ibmphp_remove_bus()`, and `ibmphp_find_resource()`.
- Uses EBDA bus metadata through `ibmphp_find_same_bus_num()` to map slot numbers to bridge secondary bus numbers.

## Integration Points

- Called by higher-level IBM slot enable/disable logic after the hardware controller has powered and connected a slot.
- Feeds all successful BAR/window allocations into `ibmphp_res.c`, so software resource state mirrors config-space programming.
- Recursively created `struct pci_func` chains are stored on the slot and later consumed by `ibmphp_unconfigure_card()`.
- Bridge handling links hot-added secondary buses into the IBM resource bus list so downstream device resources can be allocated and freed.

## Risks

- Bridge support is intentionally narrow: nested bridges, multiple subordinate buses, and VGA devices are rejected.
- Resource sizing and programming are legacy and mostly 32-bit. For 64-bit BARs, the upper dword is written as zero rather than supporting arbitrary 64-bit placement.
- `configure_bridge()` uses `PCI_DEVFN(func->function, func->device)` where most other paths use `PCI_DEVFN(device, function)`, so this code path is sensitive to historical assumptions about `struct pci_func` field contents.
- Error cleanup often handles only the current function and a fixed BAR count, so partially configured multifunction or bridged devices can leave complex cleanup requirements.
- The code programs config space directly and does not use modern PCI core resource assignment flows, making it dependent on the IBM resource manager's internal consistency.

## Test/Build Signals

- Build signal: requires IBM hotplug resource APIs and legacy PCI header/resource constants.
- Hot-add signal: successful configuration writes nonzero BARs, sets interrupt line when the pin is valid, and writes `DEVICEENABLE` to `PCI_COMMAND`.
- Bridge signal: a hot-added bridge should create or repopulate a `bus_node`, program bridge base/limit registers, and then configure devices behind it.
- Failure signal: unsupported VGA, nested bridges, missing secondary bus numbers, or insufficient I/O/MEM/PFMEM resources produce `-ENODEV`, `-EINVAL`, or `-EIO`.
