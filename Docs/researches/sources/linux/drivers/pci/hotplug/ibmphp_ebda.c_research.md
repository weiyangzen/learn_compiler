# Research: sources/linux/drivers/pci/hotplug/ibmphp_ebda.c

## Purpose

This file discovers IBM PCI hotplug topology and boot-time resource data from the Extended BIOS Data Area. It parses hot-swap and RIO EBDA blocks, builds controller, slot, bus, and resource lists, derives user-visible slot names, and registers IBM hotplug slots with the PCI hotplug core.

## Important APIs/Data Structures

- Global lists `ibmphp_ebda_pci_rsrc_head` and `ibmphp_slot_head` publish parsed resources and slot objects to the rest of the IBM hotplug driver.
- Local lists `ebda_hpc_head`, `bus_info_head`, `rio_vg_head`, `rio_lo_head`, `opt_vg_head`, and `opt_lo_head` hold parsed controller, bus, and RIO chassis/expansion metadata.
- `ibmphp_access_ebda()` is the entry point that maps EBDA memory, locates hot-swap and RIO tables, and invokes controller and resource parsing.
- `ebda_rsrc_controller()` allocates `struct controller` objects, `struct bus_info` records, and `struct slot` objects, fills slot status via `ibmphp_hpc_readslot()`, initializes device numbers, and registers slots.
- `ebda_rsrc_rsrc()` converts EBDA resource entries into `struct ebda_pci_rsrc` nodes for later resource-manager initialization.
- Lookup and cleanup helpers include `ibmphp_get_total_controllers()`, `ibmphp_get_slot_from_physical_num()`, `ibmphp_find_same_bus_num()`, `ibmphp_get_bus_index()`, and the `ibmphp_free_*_queue()` functions.

## Control Flow

- Startup calls `ibmphp_access_ebda()`, which reads the EBDA segment pointer from BIOS data area address `0x40:0x0e`, maps EBDA, then walks variable-length blocks beginning at offset `0x180`.
- A hot-swap block with signature `0x4853` must have format `4`; its `RC` sub-block describes hotplug controllers and its `RE` sub-block describes assigned PCI resources.
- A RIO block with signature `0x4752` is optionally parsed by `ebda_rio_table()` when version `3` is present. RIO detail rows are split into chassis and expansion-box lists and later condensed by `combine_wpg_for_chassis()` and `combine_wpg_for_expansion()`.
- `ebda_rsrc_controller()` walks each controller descriptor, reads slot arrays, bus arrays, and controller-specific addressing information for ISA, PCI, or Winnipeg/I2C controller types. It builds bus range metadata, creates one `struct slot` per physical slot, initializes runtime status, and finally calls `pci_hp_register()`.
- `create_file_name()` uses RIO topology when available to produce names such as `chassis<N>slot<M>` or `rxe<N>slot<M>`. Without usable RIO data, it falls back to controller type and physical slot ranges.
- `ibmphp_register_pci()` registers a small PCI driver only if a parsed controller uses PCI config-space access; `ibmphp_probe()` matches the discovered controller bus/devfn to the real `struct pci_dev`.

## Dependencies

- Uses kernel memory, list, PCI, I/O remap, and I/O port resource APIs.
- Depends on IBM hotplug types and constants from `ibmphp.h`.
- Calls IBM controller access and slot helpers including `ibmphp_hpc_readslot()`, `ibmphp_init_devno()`, and `ibmphp_hotplug_slot_ops`.
- Publishes EBDA resource entries consumed by `ibmphp_rsrc_init()` in the resource manager.
- Integrates with the generic PCI hotplug core through `pci_hp_register()` and with the PCI driver core through `pci_register_driver()`.

## Integration Points

- This is the discovery layer for the IBM hotplug driver: later control, PCI configuration, and resource-allocation code assumes the slot/controller/resource lists are populated here.
- `ibmphp_hpc.c` uses controller type and addressing fields parsed here to choose ISA, PCI config, or I2C register access.
- `ibmphp_pci.c` uses `bus_info_head` lookups to map physical slots to devices and allocate secondary bus numbers for hot-added bridges.
- `ibmphp_res.c` consumes `ibmphp_ebda_pci_rsrc_head` to seed available bus windows and already allocated device resources.
- Sysfs users see slot names and hotplug operations only after this file registers each `struct hotplug_slot`.

## Risks

- EBDA parsing is highly dependent on firmware-provided offsets, signatures, and sizes. The file has bounds checks for some reads, but many subsequent sub-block reads trust table shape.
- Resource and slot allocation has multi-step error paths; partial list population can leak or leave inconsistent state if cleanup does not cover every allocated object.
- `create_file_name()` uses a static buffer and can return `NULL` when RIO data is present but no topology match is found, making caller assumptions important.
- Controller support is limited to expected IBM controller types. Unknown `ctlr_type` aborts parsing.
- PCI slot registration return values in the final registration loop are not checked, so sysfs publication failures may not stop initialization.

## Test/Build Signals

- Build signal: successful compilation requires `ibmphp.h` declarations for the exported IBM hotplug helpers and controller/resource structures.
- Firmware signal: `ibmphp_access_ebda()` returns `-ENODEV` when neither a valid hot-swap block nor usable RIO data is found, and `-ENOMEM` on mapping/allocation failures.
- Runtime signal: debug prints from `print_ebda_hpc()`, `print_ibm_slot()`, `print_bus_info()`, and `print_ebda_pci_rsrc()` show parsed topology and resources.
- Integration signal: created hotplug slots should appear through the PCI hotplug core with names derived from chassis/RXE topology.
