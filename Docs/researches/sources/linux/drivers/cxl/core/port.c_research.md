# Research: sources/linux/drivers/cxl/core/port.c

## Purpose
`port.c` is the central topology and bus-management file for the CXL core. It defines the `cxl` bus, instantiates `cxl_port` and decoder devices, links CXL objects into sysfs, manages downstream ports and endpoint discovery, and initializes the core subsystems for regions, RAS, mailbox support, and debugfs.

## Important APIs/Data Structures
- `struct cxl_port`, `struct cxl_root`, `struct cxl_dport`, `struct cxl_ep`, `struct cxl_decoder`, `struct cxl_root_decoder`, `struct cxl_switch_decoder`, `struct cxl_endpoint_decoder`.
- Global allocators / indexes: `cxl_port_ida`, `cxl_root_buses`, per-port `decoder_ida`, `xarray` sets for dports, endpoints, and region references.
- Port/device creation APIs:
  - `devm_cxl_add_port()`, `devm_cxl_add_root()`
  - `devm_cxl_add_dport()`, `devm_cxl_add_rch_dport()`
  - `devm_cxl_enumerate_ports()`
- Decoder lifecycle APIs:
  - `cxl_root_decoder_alloc()`, `cxl_switch_decoder_alloc()`, `cxl_endpoint_decoder_alloc()`
  - `cxl_decoder_add_locked()`, `cxl_decoder_add()`, `cxl_decoder_autoremove()`
- Lookup / helper APIs:
  - `cxl_pci_find_port()`, `cxl_mem_find_port()`, `find_cxl_root()`
  - `cxl_port_setup_regs()`, `cxl_port_update_decoder_targets()`
  - `cxl_endpoint_get_perf_coordinates()`, `cxl_port_get_switch_dport_bandwidth()`
- Bus-level objects:
  - `const struct bus_type cxl_bus_type`
  - workqueue-backed helpers `cxl_bus_rescan()`, `cxl_bus_drain()`, `schedule_cxl_memdev_detach()`

## Control Flow
- Initialization starts in `cxl_core_init()`: create debugfs roots, init mailbox/memdev support, allocate the ordered workqueue, register the `cxl` bus, then initialize region and RAS subsystems. `cxl_core_exit()` reverses that order.
- Port creation flows through `cxl_port_alloc()` and `cxl_port_add()`. Root ports are named `root%d`, switch ports `port%d`, and endpoint ports `endpoint%d`. Parent-child links and sysfs symlinks are installed with devm cleanup.
- Register probing is prepared in `cxl_port_setup_regs()` / `cxl_dport_setup_regs()`, which hand a `cxl_register_map` to the register code in `regs.c`.
- Topology discovery for memory devices is driven by `devm_cxl_enumerate_ports()`. It walks ancestors of a memdev, creates missing ports/dports, retries when intermediate levels appear, and finally attaches the endpoint to the discovered topology.
- Decoder setup is split between allocation and registration. `cxl_decoder_init()` seeds default interleave state, then `cxl_decoder_add_locked()` names the decoder, populates switch targets when possible, and calls `device_add()`.
- Bus probing uses `cxl_device_id()` plus `cxl_bus_match()` / `cxl_bus_probe()` to dispatch CXL object types to registered `struct cxl_driver` instances.
- Performance data is accumulated bottom-up in `cxl_endpoint_get_perf_coordinates()`, combining per-dport coordinates, added link latency, and PCIe bandwidth limits.

## Dependencies
- Kernel device model, sysfs, debugfs, workqueues, xarray, IDA, PCI, memory-tier and lockdep infrastructure.
- CXL core headers (`cxl.h`, `cxlmem.h`, `cxlpci.h`, local `core.h`) for object definitions and helper macros.
- `regs.c` for component register discovery/mapping.
- `region.c` for region attach/detach and decoder-reset interactions.
- RAS helpers (`cxl_ras_init()`), mailbox init, memdev init, and EIJN support for error injection.

## Integration Points
- Exposes almost all topology-construction entry points consumed by ACPI-, PCI-, and memdev-facing CXL drivers.
- Supplies the shared `cxl_bus_type` used by region, pmem, dax, pmu, and other CXL child drivers.
- Coordinates with `region.c` through shared decoder/port objects and `cxl_rwsem.region`.
- Exposes debugfs interfaces for protocol error injection on qualifying downstream ports.
- Bridges non-PCI roots via `cxl_root_buses` and `devm_cxl_register_pci_bus()`.

## Risks
- Complex retry-based enumeration (`devm_cxl_enumerate_ports()`) can be sensitive to partial topology creation and device lifetime races.
- Many paths depend on precise parent/ancestor relationships; malformed platform topology can return `-ENXIO` or leave incomplete graphs.
- Decoder target population for active hardware has asymmetric behavior between endpoint, switch, and root decoders; mistakes here would mis-program interleave routing.
- Performance coordinate aggregation assumes valid CDAT-derived coordinates on dports; missing data returns errors instead of degraded estimates.
- Core init order is important: failures after partial setup must unwind bus, workqueue, region, and memdev state correctly.

## Test/Build Signals
- Strong build/export surface: many `EXPORT_SYMBOL_NS_GPL()` entries indicate this file is the core contract for other CXL modules.
- Sysfs ABI is substantial: attributes like `devtype`, `modalias`, decoder `target_list`, endpoint `mode`, and bus `flush` are user-visible signals.
- Uses `dev_dbg`, `dev_warn`, `WARN_ON_ONCE`, and lockdep assertions heavily, so dynamic testing benefits from debug kernels.
- `subsys_initcall(cxl_core_init)` makes this file part of early subsystem bring-up rather than a leaf driver.
