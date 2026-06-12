# Research: sources/linux/drivers/memory/tegra/mc.c

## Purpose
This file implements the common NVIDIA Tegra Memory Controller platform driver. It provides SoC matching, exported lookup and helper APIs, reset-controller support for MC client hot reset, EMEM timing programming, interrupt decoding, latency allowance setup, interconnect provider registration, and probe/sync-state handling.

## Important APIs and Data Structures
Exported APIs include `devm_tegra_memory_controller_get()`, `tegra_mc_probe_device()`, `tegra_mc_get_carveout_info()`, `tegra_mc_write_emem_configuration()`, and `tegra_mc_get_emem_device_count()`. `tegra_mc_reset_ops_common` is an exported common reset-operation table for SoC data.

The common driver consumes `struct tegra_mc`, `struct tegra_mc_soc`, `struct tegra_mc_client`, `struct tegra_mc_reset`, `struct tegra_mc_timing`, and SoC register descriptors from `mc.h` and public Tegra MC headers. The OF match table binds compat strings to per-SoC `tegra*_mc_soc` data compiled by the Makefile.

## Control Flow
Probe allocates and initializes the `struct tegra_mc`, maps controller registers and optional channel/broadcast resources, stores SoC data, configures DMA mask, initializes locks, runs SoC-specific probe ops, sets up interrupts, registers the reset controller when reset data exists, initializes interconnect support, and stores driver data for consumers.

Consumer lookup parses the `nvidia,memory-controller` phandle, finds the platform device, checks for initialized driver data, and registers a devm action to release the device reference. Device-specific probing dispatches to optional SoC ops.

Hot reset assertion finds a reset by ID, optionally checks current reset status, blocks DMA, waits for DMA idling with retries, and calls the SoC hotreset assert hook. Deassertion calls the SoC hook then unblocks DMA. Status delegates to the SoC reset ops.

For Tegra30-style controllers, probe helpers disable timing debug, set latency allowance defaults, load EMEM timing tables matching the fuse RAM code from DT, and provide an EMEM programming helper used by EMC drivers.

Interrupt handling reads either global channel status plus per-channel status or the legacy MC status register, decodes each set error bit, resolves client IDs against the SoC client table, reads address/status registers for the error type, logs rate-limited diagnostics, and clears interrupts.

Interconnect setup creates MC/EMC/EMEM nodes from SoC ICC data, installs translation/aggregate/get/set callbacks, and registers the provider. Sync-state forwards to interconnect sync state.

## Dependencies
The driver depends on platform/OF, clocks, interrupts, reset controller, DMA mask helpers, sorting, Tegra fuse RAM-code APIs, interconnect APIs, and SoC data compiled from adjacent files. Public structs come from `<soc/tegra/mc.h>` and local register helpers from `mc.h`.

## Integration Points
OF compatibles include Tegra20 through Tegra264 variants depending on build guards. Other devices use `nvidia,memory-controller` phandles and `devm_tegra_memory_controller_get()`. EMC drivers use `tegra_mc_write_emem_configuration()` and device-count helpers. Reset consumers use the MC reset controller, and bandwidth consumers use the interconnect provider.

## Risks
Most behavior is SoC-data driven; incorrect client tables, register offsets, interrupt masks, or reset ops produce misleading diagnostics or unsafe reset behavior. Hot reset waits only a bounded retry loop for DMA idling. Missing timing DT data is a warning, but later EMC timing changes may fail if no matching timing exists. Channelized interrupt handling depends on global status mapping and can return `IRQ_NONE` for unknown channel status.

## Test and Build Signals
Build should link all enabled `tegra*_mc_soc` symbols. Runtime signals include successful MC probe, consumer phandle lookup, reset-controller registration, interrupt diagnostics on injected MC faults, loaded timing count for the board RAM code, interconnect provider registration, and successful `tegra_mc_write_emem_configuration()` calls from an EMC driver.
