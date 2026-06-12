# Research: sources/linux/drivers/cxl/core/regs.c

## Purpose
`regs.c` is the register-discovery and mapping layer for CXL core objects. It parses CXL capability arrays and DVSEC register locator blocks, records where component/device register sub-blocks live, maps them into kernel virtual space, and provides RCRB helpers for RCD/RCH topologies.

## Important APIs/Data Structures
- Discovery maps:
  - `struct cxl_register_map`
  - `struct cxl_component_reg_map`
  - `struct cxl_device_reg_map`
  - `struct cxl_component_regs`, `struct cxl_device_regs`, `struct cxl_pmu_regs`
- Exported APIs:
  - `cxl_probe_component_regs()`
  - `cxl_probe_device_regs()`
  - `devm_cxl_iomap_block()`
  - `cxl_map_component_regs()`
  - `cxl_map_device_regs()`
  - `cxl_find_regblock_instance()`, `cxl_find_regblock()`, `cxl_count_regblock()`
  - `cxl_map_pmu_regs()`
  - `cxl_setup_regs()`
  - `cxl_dport_map_rcd_linkcap()`
  - RCRB helpers `cxl_rcrb_to_aer()`, `cxl_rcd_component_reg_phys()`

## Control Flow
- Probe path for component registers:
  - `cxl_setup_regs()` maps the raw register block,
  - `cxl_probe_regs()` dispatches by `reg_type`,
  - `cxl_probe_component_regs()` scans the component capability array at `CXL_CM_OFFSET`, identifies HDM decoder and RAS capabilities, and stores their offsets/sizes.
- Probe path for memdev registers:
  - `cxl_probe_device_regs()` walks the device capability array, recording status, mailbox, and memdev capability blocks.
  - `cxl_probe_regs()` rejects incomplete memdev capability sets.
- Mapping path:
  - `devm_cxl_iomap_block()` requests the MMIO resource region and ioremaps it.
  - `cxl_map_component_regs()` / `cxl_map_device_regs()` map only the discovered sub-blocks needed by callers.
- PCI DVSEC enumeration path:
  - `__cxl_find_regblock_instance()` parses the CXL Register Locator DVSEC, decodes each block descriptor with `cxl_decode_regblock()`, and either returns a matching instance or counts how many instances exist.
- RCRB path:
  - `cxl_rcrb_to_aer()` walks extended capabilities in the RCRB to find the AER capability offset.
  - `__rcrb_to_component()` extracts the component-register BAR from upstream or downstream RCRB headers for RCD devices.
  - `cxl_dport_map_rcd_linkcap()` maps the PCIe capability block of an RCD downstream port.

## Dependencies
- PCI config-space access and DVSEC/RCRB register layout constants.
- Kernel MMIO helpers (`ioremap`, `iounmap`, resource requests).
- CXL register layout definitions from public CXL headers and local `core.h`.
- PMU support for `cxl_map_pmu_regs()`.

## Integration Points
- Used by `port.c`, `ras.c`, PMU code, and PCI-facing CXL device drivers to bootstrap all later register access.
- RCRB helpers feed RCH/RCD-specific setup in `ras_rch.c` and port/dport initialization.
- The `cxl_register_map` object is the common handoff between discovery-time probing and steady-state MMIO mapping.

## Risks
- Enumeration trusts capability-array and DVSEC formats; malformed hardware/firmware tables can silently skip capabilities or return `-ENXIO`.
- Several helpers temporarily map raw register blocks without devm cleanup; failures must unwind explicitly and do so here.
- Incorrect size calculations for discovered capabilities would shift subsequent MMIO accesses into the wrong block.
- `cxl_decode_regblock()` rejects offsets outside BAR length, but still relies on BAR sizing being accurate.

## Test/Build Signals
- Many exported symbols and low-level logs make this a shared utility layer with wide compile-time reach.
- Error paths produce clear `dev_err`/`dev_warn` diagnostics for missing capabilities or resource request failures.
- Successful downstream functionality in ports, memdev mailboxes, RAS, and PMU setup indirectly validates this file.
