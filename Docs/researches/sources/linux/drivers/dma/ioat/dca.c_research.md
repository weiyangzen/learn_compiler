# Research: sources/linux/drivers/dma/ioat/dca.c

## Purpose
This file adds Direct Cache Access (DCA) provider support to the Intel I/OAT DMA driver. It checks whether platform DCA is enabled, discovers DCA requester slots and APIC-to-tag mapping from hardware registers, registers a `dca_provider`, and manages requester add/remove operations and CPU tag generation.

## Important APIs/Data Structures
- `system_has_dca_enabled()` is the top-level capability probe using CPUID feature presence plus BIOS enablement.
- `ioat_dca_init()` is the main initializer that inspects the I/OAT device’s DCA capability block and registers a provider.
- `struct ioat_dca_priv` stores MMIO bases, slot capacity, current requester count, the decoded tag map, and the requester slot table.
- `struct ioat_dca_slot` tracks one requester’s `pci_dev` pointer and requester ID.
- `ioat_dca_add_requester()`, `ioat_dca_remove_requester()`, `ioat_dca_get_tag()`, and `ioat_dca_dev_managed()` implement the `dca_ops` table.
- Helper routines `ioat_dca_count_dca_slots()` and `dca3_tag_map_invalid()` decode hardware tables and reject broken BIOS programming.

## Control Flow
- `ioat_dca_init()` first rejects systems without CPU DCA support or BIOS enablement, then reads the device’s DCA offset and requester-slot table size.
- If slots exist, it allocates a `dca_provider` with private storage sized for all requester slots.
- It then saves MMIO pointers, force-enables some DCA-related control bits that BIOS may have left off, reads the APICID-to-tag-map registers, masks/decodes the eight tag-map bytes, and rejects a known-invalid default BIOS map.
- If the map is valid, it registers the DCA provider against the PCI device; failure frees the provider.
- At runtime, `ioat_dca_add_requester()` admits only PCI devices, assigns the first free slot, writes the requester ID into the global requester table with the valid bit set, and increments `requester_count`.
- `ioat_dca_remove_requester()` clears the requester-table slot and decrements the count.
- `ioat_dca_get_tag()` turns a target CPU’s physical APIC ID into a DCA tag by applying the hardware-provided per-bit selection/inversion/literal mapping.

## Dependencies
- Depends on x86 CPUID support, the Linux DCA framework, PCI infrastructure, and IOAT-specific register definitions from `registers.h`.
- Includes `dma.h` and `registers.h` from the IOAT driver, so it is tightly bound to the rest of the driver built by `ioat/Makefile`.
- Assumes DCA is meaningful only for PCIe requester devices.

## Integration Points
- Registered as part of the composite `ioatdma` driver; `ioat_dca_init()` is the entry point the wider driver can call during device bring-up.
- The provider is visible to the kernel DCA framework and can serve requester devices that want CPU-targeted cache hints.
- BIOS- and hardware-programmed requester tables and tag maps are consumed directly from the device MMIO capability area.

## Risks
- Correctness depends heavily on firmware programming. The code includes a specific BIOS-workaround rejection path for an invalid default tag map and taints the kernel when it triggers.
- Requester accounting is slot-based and fixed-size; if `requester_count` and slot contents diverge, add/remove operations can fail with `-EFAULT` or leak capacity.
- CPU tag generation uses physical APIC ID bits and hardware mapping bytes; any mismatch between CPU topology assumptions and hardware configuration could produce ineffective or invalid DCA tags.
- The initializer force-enables some DCA control bits in hardware, which is pragmatic but assumes those knobs are always safe to override.

## Test/Build Signals
- Build signals include successful inclusion in `ioatdma-y` and linkage against the DCA framework.
- Runtime signals include debug output when DCA is absent in BIOS or CPU features, a one-time warning plus firmware taint when the tag map is invalid, and success/failure of `register_dca_provider()`.
- Functional validation would come from requester devices being addable/removable and obtaining stable per-CPU DCA tags through the provider callbacks.
