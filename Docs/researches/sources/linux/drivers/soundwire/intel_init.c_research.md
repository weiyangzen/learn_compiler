# Research: sources/linux/drivers/soundwire/intel_init.c

## Purpose
`intel_init.c` is the Intel SoundWire controller initialization library used by a parent audio controller. It creates one auxiliary device per enabled SoundWire link, builds a context containing all links and discovered peripherals, starts links after parent power-up, dispatches interrupts and wake events across links, and releases the controller context.

## Important APIs and Data Structures
- `sdw_intel_probe()` allocates and registers link auxiliary devices.
- `sdw_intel_startup()` starts all enabled link devices.
- `sdw_intel_exit()` resumes children, cleans up link devices, and frees context memory.
- `sdw_intel_thread()` dispatches a shared IRQ to each Cadence link.
- `sdw_intel_process_wakeen_event()` forwards wake handling to each enabled link.
- `struct sdw_intel_ctx` owns link count, mask, auxiliary link pointers, shared SHIM lock/mask, link list, and peripheral array.

## Control Flow
Probe validates resources and ACPI device presence, allocates the context and link pointer array, copies controller resource metadata, initializes the shared lock and link list, then loops over `link_mask`. Each enabled link is registered as an auxiliary device with populated `sdw_intel_link_res`. After auxiliary probe runs, this file retrieves the Cadence pointer from auxiliary driver data, appends the link to the context list, and counts slaves. It then snapshots all slave pointers into `ctx->peripherals`.

Startup iterates enabled links and calls `intel_link_startup()`. For links without clock-stop quirks, it also holds a runtime PM reference on the parent device to keep SoundWire power rails available. Exit first resumes child slave devices for each link, then disables runtime PM, drops parent references, unregisters auxiliary devices, and frees context allocations.

## Dependencies
This file depends on ACPI, auxiliary bus, PM runtime, Cadence IRQ dispatch, SoundWire Intel resource definitions, and the Intel auxiliary link driver. It exports symbols in the `SOUNDWIRE_INTEL_INIT` namespace for parent controller modules.

## Integration Points
- Called by a parent Intel audio/SOF/HDA controller after SoundWire ACPI scanning.
- Registers devices that bind to the auxiliary driver in `intel_auxdevice.c`.
- Uses Cadence data populated by auxiliary probe through `auxiliary_get_drvdata()`.
- Aggregates discovered slave devices into `ctx->peripherals` for parent use.
- Shared IRQ and wake paths fan out to all links in `ctx->link_list` or `ctx->ldev`.

## Risks
- Auxiliary probe is expected to complete enough for `auxiliary_get_drvdata()` to return Cadence data immediately after `auxiliary_device_add()`.
- Error cleanup loops must match the link-mask and current index carefully to avoid unregistering uninitialized links.
- Manual allocation is deliberate because probe can run from workqueues; missed frees are not covered by devm.
- `ctx->peripherals` stores raw slave pointers; lifetime remains tied to link/bus teardown order.

## Test and Build Signals
Build signal is successful export/import of `SOUNDWIRE_INTEL_INIT` symbols. Runtime signals include one auxiliary device per enabled link, a populated link list, valid Cadence driver data, correct shared IRQ dispatch, and clean removal without dangling runtime PM references. Tests should include sparse link masks, disabled links, auxiliary add failures, no-slave systems, and wake fan-out.
