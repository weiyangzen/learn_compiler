# Research: sources/linux/drivers/pci/controller/pci-ixp4xx.c

## Purpose

`pci-ixp4xx.c` implements the Intel IXP4xx PCI host controller driver. It programs the controller's local registers, configures PCI/AHB memory and I/O mappings, provides indirect PCI configuration access, handles platform-specific endian and abort behavior, and registers the controller as a built-in Device Tree platform host bridge.

The driver is inherited from older ARM platform support and documents open TODOs for I/O-space access testing and DMA support.

## Important APIs and Data Structures

- Register offset and bit macros define the non-prefetch access unit, controller configuration port, status/interrupt registers, DMA window registers, CSR bits, interrupt bits, PCI command encodings, and retry/timeout config register.
- `struct ixp4xx_pci` stores the device pointer, MMIO base, `errata_hammer` flag for IXP42x config-read workaround, and whether hardware is in host mode.
- `ixp4xx_readl()` and `ixp4xx_writel()` use raw native-endian accesses for SoC-local controller registers because IXP4xx peripheral byte order changes with CPU endian mode.
- `ixp4xx_pci_read_indirect()` and `ixp4xx_pci_write_indirect()` drive the non-prefetch indirect access unit through `IXP4XX_PCI_NP_*` registers.
- `ixp4xx_config_addr()` builds type 0 or type 1 PCI config addresses for root or subordinate buses.
- `ixp4xx_crp_read_config()` and `ixp4xx_crp_write_config()` access the controller's own configuration space through the Controller Configuration Port.
- `ixp4xx_pci_ops` exposes `ixp4xx_pci_read_config()` and `ixp4xx_pci_write_config()` to the PCI core.
- `ixp4xx_pci_parse_map_ranges()` and `ixp4xx_pci_parse_map_dma_ranges()` parse host bridge memory, I/O, and DMA windows into controller register programming.

## Control Flow

`ixp4xx_pci_probe()` is registered with `builtin_platform_driver_probe()`, making this effectively non-removable built-in initialization. Probe allocates a `pci_host_bridge`, stores private state in `host->sysdata`, detects the IXP42x erratum from the compatible string, maps controller registers, reports host/option mode from `IXP4XX_PCI_CSR`, and on ARM installs an imprecise external abort handler.

The probe path then parses outbound PCI memory and I/O windows. Memory windows must be exactly 64 MiB and are encoded as four 16 MiB byte lanes in `IXP4XX_PCI_PCIMEMBASE`. Optional I/O space configures `IXP4XX_PCI_AHBIOBASE`. DMA ranges are also required to be 64 MiB and program `IXP4XX_PCI_AHBMEMBASE`.

When running in host mode, the driver programs the controller's local BAR0-BAR3 to cover the first 64 MiB of AHB memory in 16 MiB chunks, BAR4 as a CSR/prefetch continuation window, BAR5 as I/O space at `0xfffffc00`, and the retry/transfer-ready timeout register.

After setup, the driver clears selected interrupt status bits, sets Initialize Complete and byte-lane/endian swap control in CSR, enables memory and bus mastering through the controller config port, and calls `pci_host_probe()`.

PCI config reads and writes use `ixp4xx_pci_read_config()` and `ixp4xx_pci_write_config()`. They compute byte-lane masks from offset/size, build the type 0/type 1 config address, issue indirect non-prefetch config commands, check for master abort via `IXP4XX_PCI_ISR_PFE`, and return normal `PCIBIOS_*` status codes.

On ARM, `ixp4xx_pci_abort_handler()` logs abort status, clears PCI master abort state in both ISR and PCI status, and advances the program counter for imprecise aborts.

## Dependencies

The file depends on Device Tree platform probing, PCI host bridge helpers, OF PCI resource parsing through the generic host bridge setup, low-level ARM fault handling when `CONFIG_ARM` is enabled, raw MMIO accessors for endian-sensitive controller registers, and PCI core config access conventions. It includes `../pci.h` for shared PCI controller declarations.

## Integration Points

- Matches Device Tree compatibles `intel,ixp42x-pci` and `intel,ixp43x-pci`.
- Provides `struct pci_ops` to the PCI core through `host->ops`.
- Uses the generic `pci_host_probe()` flow after programming controller windows.
- Relies on `bridge->windows` and `bridge->dma_ranges` populated by generic host bridge resource parsing.
- Installs a global ARM fault handler and stores context in `ixp4xx_pci_abort_singleton`, which is why the driver suppresses bind attributes and is built in.

## Risks

- Resource windows are strict: memory and DMA ranges must be exactly 64 MiB, and I/O addresses must be aligned. Bad Device Tree data fails probe or misprograms windows.
- The IXP42x erratum workaround repeatedly reads the same NP register; using it on accesses with side effects would be unsafe, as noted by the code comments.
- The singleton abort-handler design prevents safe unload/rebind and assumes only one relevant controller context.
- Endianness is delicate: controller registers use raw native-endian access, while PCI device accesses are little-endian. Mixing accessors would corrupt register programming on big-endian systems.
- The driver clears only selected interrupt status bits and does not implement a normal PCI interrupt controller path here.
- TODO comments indicate I/O-space access and DMA behavior may not be fully validated.

## Test and Build Signals

- Build signals include successful compilation for IXP4xx/ARM configurations with PCI, OF, and platform driver support.
- Probe should log controller mode and, on IXP42x, "activate hammering errata".
- Runtime validation should confirm 64 MiB MEM and DMA ranges are accepted, controller BARs are programmed in host mode, config reads enumerate downstream devices, and master aborts return `PCIBIOS_DEVICE_NOT_FOUND`.
- Big-endian configurations need specific smoke tests because raw controller access and PCI little-endian access are intentionally different.
- Fault handling can be tested by probing absent devices or error conditions that trigger imprecise external abort handling.
