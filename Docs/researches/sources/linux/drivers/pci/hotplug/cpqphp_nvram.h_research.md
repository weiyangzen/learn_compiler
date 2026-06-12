# Research: sources/linux/drivers/pci/hotplug/cpqphp_nvram.h

## Purpose

This header provides the conditional interface for Compaq NVRAM hotplug resource persistence. It lets the rest of the Compaq hotplug driver call NVRAM init/load/store functions regardless of whether NVRAM support is compiled in.

## Important APIs/Data Structures

- `compaq_nvram_init(void __iomem *rom_start)` initializes the firmware environment-variable entry point when NVRAM support exists.
- `compaq_nvram_load(void __iomem *rom_start, struct controller *ctrl)` loads persisted resource lists into a controller.
- `compaq_nvram_store(void __iomem *rom_start)` stores current resource-list state.
- When `CONFIG_HOTPLUG_PCI_COMPAQ_NVRAM` is disabled, all three functions are static inline stubs and load/store return success.

## Control Flow

The header has no runtime flow beyond the configuration switch. With NVRAM disabled, callers proceed as though no persisted state exists and no store is needed. With NVRAM enabled, calls are linked to the firmware-facing implementation in `cpqphp_nvram.c`.

## Dependencies

- The real declarations require `struct controller` and `void __iomem` to be visible from the including Compaq hotplug source.
- The configuration symbol `CONFIG_HOTPLUG_PCI_COMPAQ_NVRAM` determines whether stubs or external functions are used.

## Integration Points

- `cpqphp_core.c` calls init and store without having to wrap its own code in `#ifdef`.
- `cpqphp_pci.c` calls load while constructing available resource lists.
- `cpqphp_nvram.c` provides the real implementation when enabled.

## Risks

- Stubbed `compaq_nvram_load()` returns success, so callers cannot distinguish "feature disabled" from "loaded valid persisted state."
- Build correctness depends on including this header only after the Compaq controller type is known.
- Runtime behavior can differ substantially across builds because disabled NVRAM support changes hot-add resource discovery fallback behavior.

## Test/Build Signals

- Build signal: both configurations should compile, with stubs satisfying references when NVRAM is disabled.
- Disabled-feature signal: no firmware environment-variable calls occur, and resource discovery depends on the ROM `$HRT` table.
- Enabled-feature signal: `cpqphp_nvram.c` symbols are linked and can populate resource lists before `$HRT` parsing.
