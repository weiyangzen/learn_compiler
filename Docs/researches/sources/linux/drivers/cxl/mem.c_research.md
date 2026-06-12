# Research: sources/linux/drivers/cxl/mem.c

## Purpose

This file is the CXL bus driver for memory-expander devices. It binds a discovered `struct cxl_memdev` into the CXL topology, exposes selected debugfs and sysfs controls, attaches optional PMEM and EDAC functionality, and blocks suspend while active CXL memory remains in use.

## Important APIs/Data Structures

- `cxl_mem_probe()` is the main bind path.
- Debug helpers `cxl_mem_dpa_show()`, `cxl_debugfs_poison_inject()`, and `cxl_debugfs_poison_clear()` expose DPA and poison operations through debugfs when the command set allows them.
- The `trigger_poison_list` sysfs attribute calls `cxl_trigger_poison_list()` and is visibility-gated by `cxl_mem_visible()`.
- `struct cxl_driver cxl_mem_driver` binds to `CXL_DEVICE_MEMORY_EXPANDER`.

## Control Flow

- Probe starts in `cxl_mem_probe()`, which first rejects devices whose media is not ready or whose detach work is still pending.
- It creates a debugfs directory, conditionally exposes poison controls, and registers cleanup with `devm_add_action_or_reset()`.
- The driver then calls `devm_cxl_enumerate_ports()`, finds the parent port with `cxl_mem_find_port()`, optionally creates an nvdimm bridge path via `devm_cxl_add_nvdimm()`, and publishes the endpoint into the CXL topology with `devm_cxl_add_endpoint()`.
- If an attach callback is present it is invoked, EDAC registration is attempted, and finally the file increments the global active-mem counter so suspend remains disabled until cleanup runs.

## Dependencies

- Debugfs, device-core, PCI, and devm cleanup infrastructure.
- Shared memdev definitions from `cxlmem.h` and PCI helpers from `cxlpci.h`.
- Optional PMEM and EDAC support wired in from other CXL modules.

## Integration Points

- Relies on `pci.c` to create and initialize the underlying `struct cxl_memdev`.
- Relies on `port.c` to provide a usable port ancestry and endpoint registration target.
- Hands PMEM-capable devices to `pmem.c` by creating the nvdimm-facing objects when persistent capacity exists.

## Risks

- The driver intentionally tolerates topology races by deferring reattach when detach work is pending; changing that behavior can produce duplicate or stale endpoint attachments.
- Debugfs poison hooks bypass higher-level orchestration and are only safe when command availability bits are correct.
- Suspend blocking is conservative; any regression in the active-count cleanup path would leave suspend permanently disabled.

## Test/Build Signals

- Build signal: the module registers via `module_cxl_driver(cxl_mem_driver)` and depends on matching CXL bus ids and sysfs group wiring.
- Runtime signal: successful endpoint creation, `trigger_poison_list` visibility on supporting devices, and optional nvdimm/EDAC attachment show that probe completed correctly.

