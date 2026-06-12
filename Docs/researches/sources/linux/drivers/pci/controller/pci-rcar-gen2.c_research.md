# Research: sources/linux/drivers/pci/controller/pci-rcar-gen2.c

## Purpose

`pci-rcar-gen2.c` provides internal PCI bus support for Renesas R-Car Gen2/RZ/N1 style AHB-PCI bridge hardware. It initializes the bridge used by built-in USB host PCI functions, maps host/device config space, configures PCI-AHB and AHB-PCI windows, enables bridge interrupts, and registers a built-in platform PCI host bridge.

## Important APIs and Data Structures

- Register macros describe AHB-PCI communication offsets, PCI-AHB and AHB-PCI window control, interrupt enable/status bits, AHB bus mode, USB control/reset bits, arbiter control, and unit revision.
- `struct rcar_pci` stores the device, bridge register base, memory resource for OHCI/EHCI registers, config resource, and IRQ number.
- `rcar_pci_cfg_base()` is the `map_bus` callback for generic PCI config read/write helpers.
- Optional debug-only error IRQ support uses `rcar_pci_err_irq()` and `rcar_pci_setup_errirq()` under `CONFIG_PCI_DEBUG`.
- `rcar_pci_setup()` performs hardware reset, window sizing, mapping, bridge command setup, and interrupt enablement.
- `rcar_pci_ops` uses `pci_generic_config_read()` and `pci_generic_config_write()` over `rcar_pci_cfg_base()`.

## Control Flow

`rcar_pci_probe()` allocates a `pci_host_bridge`, maps the controller/config resource, obtains the second memory resource used for AHB-PCI memory mapping, validates 64 KiB alignment, gets the IRQ, installs `rcar_pci_ops`, sets `PCI_REASSIGN_ALL_BUS`, calls `rcar_pci_setup()`, and finally enters the generic `pci_host_probe()` path.

`rcar_pci_setup()` obtains the first DMA memory range from the host bridge. If no DMA range is present, it defaults to a 1 GiB window at `0x40000000`. It enables runtime PM, reads and logs the PCI unit revision, asserts USB host and PLL reset while disabling direct power down, deasserts reset, selects a PCI-AHB window size of 256 MiB, 512 MiB, 1 GiB, or 2 GiB, configures AHB master/slave mode, enables PCI arbiter requests and bypass mode, programs PCI-to-AHB and AHB-to-PCI windows, writes BAR0/BAR1 values for bridge communication and memory, enables SERR/parity/memory/master command bits, enables PCI interrupt sources A/B/PME, and optionally enables error IRQ handling.

Config-space access is limited by `rcar_pci_cfg_base()`. Only the root bus is supported, functions other than zero are rejected, slots above 2 are rejected, and slot 0 config offsets at or above `0x40` are rejected because bridge logic only exposes registers up to that point. The callback switches AHB-PCI window 1 between host and device configuration mode and returns the corresponding register address.

When `CONFIG_PCI_DEBUG` is enabled, the shared IRQ can be requested for error handling. The handler checks `RCAR_PCI_INT_ALLERRORS`, logs the status, clears those bits, and returns `IRQ_HANDLED`; otherwise it returns `IRQ_NONE`.

## Dependencies

The driver depends on platform/OF probing, PCI host bridge helpers, generic PCI config access helpers, runtime PM, MMIO accessors, IRQ support, OF address parsing, and standard kernel resource management. It includes `../pci.h` for shared PCI controller support.

## Integration Points

- Matches `renesas,pci-r8a7790`, `renesas,pci-r8a7791`, `renesas,pci-r8a7794`, `renesas,pci-rcar-gen2`, and `renesas,pci-rzn1`.
- Registers with `builtin_platform_driver()`, using `suppress_bind_attrs` because it is intended as built-in platform support.
- Exposes the controller through `pci_host_probe()` with generic config access callbacks.
- Uses host bridge DMA ranges to size and translate the PCI-AHB mapping.
- Calls `pci_add_flags(PCI_REASSIGN_ALL_BUS)` to force PCI bus reassignment for this internal topology.

## Risks

- The config mapping deliberately exposes only a small fixed topology: root bus only, function 0 only, slots 0 through 2 only. Any unexpected hardware topology will not enumerate.
- Slot 0 config access above `0x40` returns `NULL`, so standard extended capability probing is not available for the bridge function.
- If the DMA range size is not one of the supported window sizes, the driver warns and falls back to 256 MiB, which may not match firmware intent.
- `pm_runtime_get_sync()` is called without corresponding error handling in setup; runtime PM failures could leave hardware partially initialized.
- The second memory resource must exist, be nonzero, and be 64 KiB aligned; otherwise probe fails.
- Error IRQ handling only exists with `CONFIG_PCI_DEBUG`; production builds enable normal PCI interrupt sources but do not log bridge errors through this handler.

## Test and Build Signals

- Build requires PCI, OF/platform support, runtime PM, and Renesas platform configuration.
- Probe should log the PCI unit revision and successfully complete `pci_host_probe()`.
- Device enumeration should find only the expected internal USB host PCI functions on root bus slots supported by `rcar_pci_cfg_base()`.
- Resource testing should cover DMA ranges of 256 MiB, 512 MiB, 1 GiB, and 2 GiB, plus the fallback warning for unsupported sizes.
- Debug builds can validate error IRQ clearing by enabling `CONFIG_PCI_DEBUG` and checking for "error irq" logs on bridge error status.
