# Research: sources/linux/drivers/bcma/host_soc.c

## Purpose
This file is the BCMA host adapter for on-SoC BCMA interconnects. Unlike the PCI host path, it performs direct MMIO reads/writes against permanently mapped core and wrapper addresses, supports both early boot registration and device-tree-driven platform probing, and connects SoC buses to the generic BCMA bus core.

## Important APIs/Data Structures
- `bcma_host_soc_read8/16/32`, `write8/16/32`: direct register access through `core->io_addr`.
- `bcma_host_soc_aread32/awrite32`: wrapper/agent access through `core->io_wrap`.
- `static const struct bcma_host_ops bcma_host_soc_ops`: SoC-specific host ops installed onto the bus.
- `int __init bcma_host_soc_register(struct bcma_soc *soc)`: early host registration that maps only the first core and initializes the bus.
- `int __init bcma_host_soc_init(struct bcma_soc *soc)`: early scan/basic registration path using `bcma_bus_early_register()`.
- `bcma_host_soc_probe()` / `bcma_host_soc_remove()`: OF/platform-driver lifecycle for runtime-probed SoC buses.

## Control Flow
- Early embedded callers can use `bcma_host_soc_register()` to map a minimal MMIO window at `BCMA_ADDR_BASE`, install host ops, and call `bcma_init_bus()` without doing a full registration.
- `bcma_host_soc_init()` then performs `bcma_bus_early_register()`, which scans the EROM and initializes only the essential cores needed during early boot.
- In the device-tree path, `bcma_host_soc_probe()` allocates a `bcma_bus`, maps MMIO from the node, installs host ops, initializes the bus, and performs a full `bcma_bus_register()`.
- Wrapper accesses are guarded with `WARN_ONCE` so callers notice cores that lack `io_wrap`.

## Dependencies
- BCMA private headers and `scan.h` for base-address constants.
- Linux OF helpers `of_iomap`, `of_device_id`, and platform-driver infrastructure.
- The generic BCMA bus registration logic in `main.c`.

## Integration Points
- `main.c` registers the platform driver through `bcma_host_soc_register_driver()`.
- SoC-specific BCMA consumers can use the early-registration helpers before normal driver model bring-up.
- All SoC-hosted BCMA cores rely on this file’s `bcma_host_ops` for register and wrapper access.

## Risks
- Early registration maps only one core-sized MMIO region initially, so scanning depends on the first-core mapping being enough to reach the EROM.
- Direct block I/O helpers assume stable, byte/word/dword-aligned register semantics and do not add extra ordering beyond the raw access primitives.
- Wrapper access can legitimately be absent for some cores; callers must tolerate `~0` return or warnings.

## Test/Build Signals
- OF-compatible string: `"brcm,bus-axi"`.
- Compiled platform driver hooks plus the exported early-init helpers are the main build signals.
- Operational success means the BCMA bus can be scanned on SoC systems, device-tree child IRQ/DMA setup works, and early boot users can access ChipCommon/MIPS cores before full probe.
