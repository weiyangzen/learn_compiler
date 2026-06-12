# Research: sources/linux/drivers/platform/x86/intel/pmt/class.c

## Purpose
`class.c` implements the Intel PMT class driver. It provides the common `/sys/class/intel_pmt` device model, binary sysfs data file handling, MMIO mapping, mmap support, PMT entry registration/destruction, and helper reads used by PMT telemetry, crashlog, and discovery feature drivers.

## Important APIs/Data Structures
- `intel_pmt_class` is the exported class with common device attributes.
- `intel_pmt_is_early_client_hw()` checks VSEC quirks for early client hardware address handling.
- `pmt_telem_read_mmio()` reads PMT data, optionally via callbacks, with a special 64-bit aligned read path for Sapphire Rapids PUNIT GUID.
- Sysfs attributes `guid`, `size`, and `offset` describe PMT entries.
- `intel_pmt_populate_entry()` decodes access type and base address using discovery resources, PCI BARs, and early-client quirks.
- `intel_pmt_dev_create()` maps the discovery table, invokes namespace-specific header decode, populates the entry, and registers the PMT class device.
- `intel_pmt_dev_destroy()` removes sysfs files/groups, unregisters the device, and erases the xarray ID.

## Control Flow
Feature drivers call `intel_pmt_dev_create()` with an `intel_pmt_entry`, namespace, VSEC device, and resource index. The function maps the discovery resource, lets the namespace decode its header, computes the data base address and size, allocates an ID from the namespace xarray, creates a class device, installs optional feature attributes, maps the data MMIO range if nonzero, creates the binary data file, and optionally registers a telemetry endpoint. Errors unwind in reverse order.

Reads from the binary sysfs file clamp offset/count to entry size, then call `pmt_telem_read_mmio()`. Mmap rejects writable mappings and remaps the physical PMT range uncached.

## Dependencies
The file depends on Intel VSEC auxiliary devices, PCI resources, xarrays, sysfs, MMIO helpers, and optional PMT callbacks from `class.h`/`telemetry.h`.

## Integration Points
Crashlog and telemetry drivers use the exported create/destroy functions with their own `intel_pmt_namespace` implementations. PMC core indirectly depends on this class because PMT telemetry endpoints are used for LPM requirement and die C6 readings. Discovery devices share the class but hide common attributes through `intel_pmt_attr_visible()`.

## Risks
Address calculation differs between local, BARID, and early-client hardware, so resource mistakes can map the wrong physical range. The special GUID-based 64-bit read path requires 8-byte alignment and returns `-EFAULT` otherwise. Binary sysfs mmap exposes device memory read-only to userspace, so size and page-boundary calculations must be correct.

## Test/Build Signals
Build signals include successful `pmt_class.o` compilation and namespace exports. Runtime signals are `/sys/class/intel_pmt/<name><id>/guid`, `size`, `offset`, and binary files. KUnit discovery tests exercise higher-level PMT discovery built on this class.
