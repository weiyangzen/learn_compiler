# Research: sources/linux/drivers/firewire/init_ohci1394_dma.c

## Purpose
This file implements the early-boot `ohci1394_dma=early` path for x86-style direct PCI probing of OHCI-1394 controllers. Its role is to reset every discovered OHCI FireWire controller before the normal FireWire stack owns it, bring the link up far enough to participate on the bus, wait out bus resets, and enable physical DMA access for early remote debugging.

## Important APIs/Data Structures
The externally visible state is `init_ohci1394_dma_early`, set by the `early_param("ohci1394_dma", setup_ohci1394_dma)` handler, and `init_ohci1394_dma_on_all_controllers()`, which performs the actual PCI scan. The local `struct ohci` only wraps the fixed MMIO register mapping. Inline helpers `reg_read()`, `reg_write()`, `get_phy_reg()`, and `set_phy_reg()` provide the minimal MMIO and PHY access needed before normal driver services exist.

## Control Flow
`setup_ohci1394_dma()` recognizes the `early` option and marks early DMA initialization as requested. `init_ohci1394_dma_on_all_controllers()` first checks `early_pci_allowed()`, then walks buses 0-31, slots 0-31, and functions 0-7 using `read_pci_config()`. Matching functions whose class is `PCI_CLASS_SERIAL_FIREWIRE_OHCI` are passed to `init_ohci1394_controller()`. That function reads BAR0, maps it through `FIX_OHCI1394_BASE`, and calls `init_ohci1394_reset_and_init_dma()`. The reset path performs an OHCI soft reset, enables LPS, clears interrupts, initializes bus/link registers, enables ports that report a connection, waits for reset events to settle through polling, then writes the physical request filters and upper bound to expose low physical memory.

## Dependencies
This code depends on early direct PCI config access from `asm/pci-direct.h`, fixmap mapping from `asm/fixmap.h`, MMIO accessors, early delay loops, and register definitions from `ohci.h`. It intentionally avoids normal PCI device registration, interrupt handling, DMA mapping APIs, and the main FireWire core because it runs before normal device discovery.

## Integration Points
The file integrates with architecture boot code through `linux/init_ohci1394_dma.h` and the `ohci1394_dma=early` kernel command-line parameter. It shares the OHCI register map with the main `ohci.c` driver but does not share its `fw_ohci` state. After boot proceeds, the normal FireWire stack can claim the same controllers and is expected to reinitialize them.

## Risks
Enabling unfiltered physical DMA for the low 4GB is intentionally powerful and security-sensitive. The scan is a "poor man's PCI discovery" and assumes one FireWire controller per PCI device after a matching function is initialized. All register waits are polling loops with bounded retries and no interrupt fallback, so unusual hardware timing can silently produce incomplete initialization. Because this code touches hardware before the regular PCI driver model, it must remain strictly init-only and must not race with the normal OHCI driver.

## Test/Build Signals
Build coverage comes from architecture configurations that include early OHCI DMA support and provide `FIX_OHCI1394_BASE`. Runtime signals are early kernel log lines announcing each initialized controller and the final completion message. Useful negative signals include no action when `early_pci_allowed()` is false, no controller logs without the `ohci1394_dma=early` option, and lack of remote physical DMA after subsequent FireWire-stack bus resets unless the stack reenables it.
