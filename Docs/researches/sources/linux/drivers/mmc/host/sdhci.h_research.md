# Research: sources/linux/drivers/mmc/host/sdhci.h

## Purpose

This header defines the SDHCI hardware register map, bit fields, descriptor layouts, host state structure, low-level operations table, MMIO accessors, and exported core helper prototypes used by `sdhci.c` and SDHCI wrapper drivers. It is the contract between the generic SDHCI core and vendor/platform-specific implementations.

## Important APIs and Data Structures

- Register offsets and bit definitions cover command, transfer mode, present state, host control, power, clock, timeout, interrupts, capabilities, ADMA, preset values, and version registers.
- ADMA structures `struct sdhci_adma2_32_desc` and `struct sdhci_adma2_64_desc` define descriptor memory format used by the core DMA path.
- `enum sdhci_cookie` tracks scatterlist DMA mapping ownership: unmapped, pre-mapped by `pre_req`, or mapped by request preparation.
- `struct sdhci_host` is the central runtime state. It contains hardware identity, quirks, IRQ/MMIO, MMC host pointer, operation callbacks, flags, version/capability fields, clock/power state, active request pointers, PIO iterator state, DMA buffers/descriptors, workqueue/timers, PM state, CQE state, tuning state, and private tail storage.
- `struct sdhci_ops` is the platform hook table for register access overrides, clock/power/reset, IRQ filtering, DMA setup, timeout policy, tuning, UHS signaling, voltage switching, request completion, vendor register dumps, and UHS2 hooks.
- Inline accessors `sdhci_readl/readw/readb()` and `sdhci_writel/writew/writeb()` either call `sdhci_ops` accessors when `CONFIG_MMC_SDHCI_IO_ACCESSORS` is enabled or use native MMIO helpers directly.

## Control Flow

The header itself has no executable control flow beyond inline accessors, but it defines how control is routed. The generic core calls MMIO through the inline accessors; if a host supplies accessor callbacks, all register reads/writes can be intercepted by platform code. Host setup and request execution in `sdhci.c` interpret `struct sdhci_host` flags and quirks from this header to decide reset, DMA, tuning, interrupt, and power behavior.

Wrapper drivers allocate a host with private storage, retrieve that storage through `sdhci_priv()`, assign `host->ops`, `host->quirks`, `host->quirks2`, `host->ioaddr`, `host->irq`, and often `host->hw_name`, then call exported lifecycle functions declared here. The core uses `private[]` at the end of `struct sdhci_host` to allow platform-specific private data without a second allocation in many wrappers.

## Dependencies

This header depends on Linux bit macros, scatterlist, compiler attributes, I/O helpers, LED declarations, interrupt types, and MMC host definitions. It is included by the generic core and many SDHCI platform, PCI, ACPI, and OF drivers.

## Integration Points

- `sdhci_ops` is the main integration point for vendor behavior. Platform drivers can replace only the operations they need while sharing the generic core.
- Register constants are consumed by both the core and wrappers that program vendor-adjacent SDHCI registers.
- Quirk bits form a compatibility interface for hardware deviations, allowing platform drivers to change core behavior without forking the request engine.
- Function prototypes expose the reusable core services used by other SDHCI-related files, including clock/power helpers, tuning helpers, CQE helpers, PM helpers, and host lifecycle functions.

## Risks

Changes to register bits, quirk definitions, or `struct sdhci_host` semantics have wide blast radius across all SDHCI drivers. Adding flags must avoid bit collisions and preserve ABI expectations inside the kernel build. Accessor callback behavior must match the width and ordering expectations of the core. Descriptor structure packing and alignment are critical for DMA correctness. The `private[]` tail means structure layout changes can affect cache alignment and wrapper private data placement.

## Test/Build Signals

Compilation of the SDHCI core and several wrapper drivers is the primary build signal. Important configuration variations include `CONFIG_MMC_SDHCI_IO_ACCESSORS`, `CONFIG_LEDS_CLASS`, `CONFIG_MMC_SDHCI_EXTERNAL_DMA`, and `CONFIG_PM`. Runtime signals come indirectly from `sdhci.c`: successful host registration, correct DMA mode selection, clean suspend/resume, successful tuning, and absence of register-dump errors or unexpected interrupt logs.
