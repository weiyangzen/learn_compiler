# Research: sources/linux/sound/soc/apple/mca.c

## Purpose
This is the Apple Silicon MCA ASoC platform driver. It models MCA clusters as DPCM frontends and I2S ports as backends, routes frontends to backend ports, manages per-cluster clocks and power domains, configures SERDES and DMA adapters, and provides DMAEngine-backed PCM operations.

## Important APIs and Data Structures
`struct mca_cluster` represents one MCA cluster with MMIO base, clock, power domain, DMA channels, port routing state, clock-use flags, and TDM settings. `struct mca_data` owns global switch MMIO, reset, root power domain, a routing mutex, and a counted cluster array. Important callbacks are `mca_fe_ops`, `mca_be_ops`, `mca_component`, and `apple_mca_probe()`.

## Control Flow
Probe maps cluster and switch resources, derives cluster count from resource size, attaches root and per-cluster power domains, resets hardware, creates one FE and one BE DAI per cluster, and registers the ASoC component. FE startup constrains channels, FE hw_params configures TDM/SERDES, DMA adapter padding, sync generator periods, and clock rate. BE startup chooses the FE driving a port and programs port clock/data selection. PCM callbacks request DMA channels, refine runtime constraints, configure slave windows, trigger DMA, and report position.

## Dependencies
The driver depends on OF platform devices, clock and reset APIs, PM domains and device links, DMAEngine and OF DMA channel lookup, regmap-adjacent MMIO access, and ASoC DPCM/component APIs.

## Integration Points
Device tree references target backend DAIs such as `mca-i2s-N`; machine drivers create DAPM routes that select FE-to-BE paths. DMA channel names are generated per cluster (`txNa` and, with this build, `rxNb`).

## Risks
The source snapshot contains an apparent duplicated line in `mca_fe_early_trigger()` that would be a compile risk. The routing model rejects multiple FEs per BE and relies on mutex-protected `port_driver` for cross-cluster state. SERDES configuration contains undocumented bits and a TODO about DMA adapter semantics.

## Test and Build Signals
Build signals include clean compilation with OF, DMAEngine, PM domain, reset, and ASoC DPCM APIs. Runtime signals are component registration, expected FE/BE DAI names, successful DMA channel allocation, stable clock enable/disable across DAPM/PCM transitions, and working playback/capture through routed I2S ports.
