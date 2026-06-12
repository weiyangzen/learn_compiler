# Research: sources/linux/drivers/dma/Kconfig

## Purpose
This `Kconfig` file is the configuration root for Linux DMA engine support. It defines the core DMA engine menu, global debug toggles, common helper symbols, and a large set of per-controller driver options, including the AMD subdirectory pulled in later in the file.

## Important APIs/Data Structures
- Top-level symbols:
  - `DMADEVICES`
  - `DMADEVICES_DEBUG`
  - `DMADEVICES_VDEBUG`
  - `DMA_ENGINE`
  - `DMA_VIRTUAL_CHANNELS`
  - `DMA_ACPI`
  - `DMA_OF`
- Relevant driver options in this work item:
  - `ALTERA_MSGDMA`
  - `AMBA_PL08X`
- Nested inclusion:
  - `source "drivers/dma/amd/Kconfig"`

## Control Flow
- `menuconfig DMADEVICES` gates the entire submenu on `HAS_DMA`.
- If enabled, the file exposes core helper booleans and per-driver config entries.
- Drivers select shared framework pieces like `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS` rather than open-coding those dependencies.
- The AMD-specific subtree is injected near the bottom via `source`.

## Dependencies
- Architecture/platform symbols such as `HAS_DMA`, `ACPI`, `OF`, `ARM_AMBA`, `PCI`, and various SoC selectors.
- Kconfig dependency/select mechanics are the only logic here.

## Integration Points
- `drivers/dma/Makefile` consumes the resulting `CONFIG_*` symbols to decide which objects or subdirectories build.
- Driver-local Kconfigs, especially `drivers/dma/amd/Kconfig`, extend this menu under the same `DMADEVICES` umbrella.

## Risks
- Misstated `select` dependencies can force in framework code unexpectedly.
- Some entries are `bool`, others `tristate`; module-vs-built-in expectations depend on those exact types.
- The file is broad and cross-platform, so local changes can affect unrelated DMA families.

## Test/Build Signals
- Main build signals are whether `CONFIG_DMADEVICES` and the derived driver symbols are set in a kernel configuration.
- Debug toggles feed directly into compiler flags in `drivers/dma/Makefile`.
