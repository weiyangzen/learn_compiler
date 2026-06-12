# Research: sources/linux/drivers/bus/moxtet.c

## Purpose
`moxtet.c` is the bus driver for the Turris MOX module backplane exposed over SPI. It discovers the attached module topology, creates one child device per module slot, exports per-module sysfs metadata and read/write helpers, builds a nested IRQ domain for modules that expose interrupt lines through the shift-register protocol, and optionally exposes debugfs views of raw input/output state.

## Important APIs/Data Structures
- Bus/device-model entry points are `__moxtet_register_driver()`, `moxtet_match()`, `moxtet_alloc_device()`, `moxtet_add_device()`, `of_register_moxtet_devices()`, and `moxtet_register_devices_from_topology()`.
- Module metadata is encoded in `mox_module_table[]`, which maps module IDs to names, IRQ base offsets, IRQ counts, and human-readable descriptions.
- SPI/topology helpers are `moxtet_find_topology()`, `moxtet_spi_read()`, `moxtet_device_read()`, `moxtet_device_write()`, and `moxtet_device_written()`.
- IRQ support uses `moxtet_set_irq()`, `moxtet_irq_domain_map()`, `moxtet_irq_domain_xlate()`, `moxtet_irq_read()`, `moxtet_irq_thread_fn()`, `moxtet_irq_setup()`, and `moxtet_irq_free()`.
- Optional debugfs views are implemented by `input_fops` and `output_fops`.

## Control Flow
- `moxtet_init()` registers the custom `moxtet` bus and then registers the SPI driver; `moxtet_probe()` is the real hardware entry point.
- Probe configures SPI, allocates the shared `struct moxtet`, obtains the parent IRQ from DT, reads the module chain with `moxtet_find_topology()`, and records both module IDs and which nested IRQ lines exist.
- If any module provides interrupts, `moxtet_irq_setup()` creates a linear IRQ domain, maps active hardware IRQs, installs the irqchip, and requests one threaded parent IRQ.
- Child devices are created from both firmware description (`of_register_moxtet_devices()`) and physical topology (`moxtet_register_devices_from_topology()`), with duplicate suppression in `moxtet_add_device()`.
- Runtime module I/O uses SPI shift-register transfers: `moxtet_device_read()` fetches the current per-slot nibble, while `moxtet_device_write()` updates the transmit latch array and pushes it out over SPI.
- The parent threaded IRQ repeatedly samples the shift-register state via `moxtet_irq_read()`, masks disabled lines, and dispatches nested IRQs until no asserted child line remains.

## Dependencies
- Depends on the SPI subsystem, OF/IRQ firmware data, the Linux device model, generic IRQ domains, and optional `CONFIG_DEBUG_FS`.
- Uses `<linux/moxtet.h>` and DT binding constants from `<dt-bindings/bus/moxtet.h>` for the public bus contract and hardware IRQ numbering.

## Integration Points
- MOX module client drivers register against the `moxtet` bus, matching either DT nodes below the SPI device or static module ID tables.
- Device tree can predeclare individual child modules, while the runtime topology scan can still instantiate devices for physically present modules not explicitly described in DT.
- Userspace sees module metadata via sysfs and, when enabled, raw SPI state through debugfs `moxtet/input` and `moxtet/output`.

## Risks
- Duplicate device creation is possible because topology-derived and OF-derived enumeration both run; the file mitigates that with a bus-wide duplicate check, but mismatched IDs or indices would still create conflicting devices.
- The IRQ thread polls the SPI state repeatedly until all nested IRQ lines clear; a misbehaving module can keep the thread busy indefinitely.
- Module IDs are packed in 4-bit fields read from hardware. Unknown IDs are tolerated, but missing or malformed topology bytes can make the bus partially usable with degraded IRQ mapping.

## Test/Build Signals
- Expected bring-up logs include `Found MOX A ...` and per-module discovery lines from `moxtet_find_topology()`.
- Sysfs attributes `module_id`, `module_name`, and `module_description` confirm correct child instantiation and module-table decoding.
- Validation should cover SPI read/write round trips, duplicate suppression between DT and topology discovery, nested IRQ dispatch for known modules, and debugfs read/write behavior when `CONFIG_DEBUG_FS` is enabled.
