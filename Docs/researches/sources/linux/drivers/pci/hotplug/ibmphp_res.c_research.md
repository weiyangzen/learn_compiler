# Research: sources/linux/drivers/pci/hotplug/ibmphp_res.c

## Purpose

This file is the IBM hotplug driver's private PCI resource manager. It converts EBDA resource entries into per-bus resource windows and allocated-resource lists, finds free aligned regions for hot-added devices and bridges, tracks bridge-created secondary buses, and removes resources during hot-remove or module cleanup.

## Important APIs/Data Structures

- The global `gbuses` list contains `struct bus_node` objects. Each bus has I/O, memory, and prefetchable-memory range lists plus allocated resource lists.
- `struct range_node` records available windows and a `rangeno` used to group resource allocations by range.
- `struct resource_node` records allocated resources and is linked through `next` within a range and `nextRange` between ranges.
- `ibmphp_rsrc_init()` seeds `gbuses` from `ibmphp_ebda_pci_rsrc_head`.
- Allocation APIs include `ibmphp_check_resource()`, `ibmphp_add_resource()`, `ibmphp_remove_resource()`, `ibmphp_find_resource()`, and `ibmphp_add_pfmem_from_mem()`.
- Bus lifecycle APIs include `ibmphp_find_res_bus()`, `ibmphp_remove_bus()`, and `ibmphp_free_resources()`.

## Control Flow

- Initialization walks EBDA resource entries. Primary bus resources create or extend `bus_node` range lists; device resources create `resource_node` entries and are inserted into the matching bus/range.
- If a device resource appears before its bus range, the manager creates an error/skeleton bus and assigns `rangeno = -1`. Later `fix_resources()` resolves those records when the corresponding range appears.
- After EBDA import, `update_bridge_ranges()` scans existing PCI-to-PCI bridges and reconstructs secondary bus windows that firmware did not expose as primary bus resources.
- `once_over()` handles firmware cases where prefetchable memory allocations actually live inside normal memory windows, moving them to `firstPFMemFromMem` and adding a matching MEM allocation.
- `ibmphp_check_resource()` searches for the smallest fitting hole across a bus's ranges, enforcing normal BAR alignment or bridge window alignment, then fills `start` and `end` in the requested resource.
- Removal APIs unlink resource nodes, special-case prefetchable-from-memory allocations, remove bridge ranges from parent bus allocations, and free bus/range/resource lists.

## Dependencies

- Consumes `struct ebda_pci_rsrc` records populated by `ibmphp_ebda.c`.
- Provides allocation and removal services to `ibmphp_pci.c`.
- Uses the shared `ibmphp_pci_bus` object for direct PCI config-space scanning in `update_bridge_ranges()`.
- Depends on IBM hotplug resource constants such as `IO`, `MEM`, `PFMEM`, `IOBRIDGE`, `MEMBRIDGE`, `PRIMARYBUSMASK`, and EBDA resource masks.
- Uses kernel linked lists and PCI config constants.

## Integration Points

- This file is the authoritative software model of IBM hotplug resource ownership. Hot-add code must call `ibmphp_check_resource()` before programming config-space BARs and then `ibmphp_add_resource()` after selecting an address.
- Hot-remove code calls `ibmphp_find_resource()` and `ibmphp_remove_resource()` to reconcile config-space BARs with internal allocation records.
- Bridge hot-add calls `ibmphp_find_res_bus()` and `ibmphp_remove_bus()` to create and tear down secondary bus windows.
- Debug and diagnostics can use `ibmphp_print_test()` to dump current range and allocation lists.

## Risks

- The list topology is intricate: resources are ordered both within ranges and across ranges. Incorrect `next` or `nextRange` maintenance can lose resources or corrupt traversal.
- `ibmphp_check_resource()` temporarily decrements `res->len` and must restore it on every successful return; callers must not reuse a failed resource node assuming the original length is preserved.
- Firmware ordering quirks are handled by `rangeno = -1` and later fixups, which makes initialization sensitive to complete range discovery.
- Bridge-window reconstruction assumes simple bridges with one secondary bus and no video/ISA complexity behind them.
- Address types are mostly `u32`; the 64-bit prefetchable bridge path is only conditionally widened and remains constrained by surrounding data structures.

## Test/Build Signals

- Build signal: this file requires IBM resource type definitions and EBDA list symbols from `ibmphp.h`.
- Initialization signal: `ibmphp_rsrc_init()` should leave `gbuses` populated with primary bus ranges and existing device allocations, then return `0`.
- Allocation signal: `ibmphp_check_resource()` followed by `ibmphp_add_resource()` should place a new node in the correct bus/range with aligned `start` and `end`.
- Cleanup signal: `ibmphp_free_resources()` should empty all bus, range, normal resource, and prefetchable-from-memory lists.
