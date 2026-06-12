# Research: sources/linux/drivers/scsi/aic7xxx/aic79xx.h

## Purpose
`aic79xx.h` is the central hardware/core interface header for the Adaptec AIC79xx Ultra320 SCSI driver. It defines chip identity flags, feature and bug masks, controller state, hardware SCB layouts, scatter-gather formats, target-mode structures, transfer negotiation state, SEEPROM/VPD formats, flexport controls, and core function declarations.

## Important APIs/Data Structures
- `ahd_chip`, `ahd_feature`, `ahd_bug`, and `ahd_flag` enumerate chip type, supported features, silicon errata workarounds, and runtime configuration flags.
- `struct hardware_scb` mirrors the sequencer-visible SCB layout, including shared initiator/target data, tag/control/SCSI ID/LUN fields, CDB/task fields, data pointer/count, SG pointer, bus addresses, and long LUN bytes.
- `struct scb` wraps a hardware SCB with OS/core metadata: list links, collision state, I/O context, flags, DMA map nodes, SG/sense buffers, bus addresses, and retry counters.
- `struct scb_data` manages free SCBs, collision-domain lists, tag-to-SCB index, DMA tags, map-node lists, and allocation counts.
- Target-mode structures include `struct target_cmd`, `struct ahd_tmode_event`, optional `struct ahd_tmode_lstate`, and `struct ahd_tmode_tstate`.
- Transfer negotiation structures include `struct ahd_transinfo`, `struct ahd_initiator_tinfo`, `struct ahd_devinfo`, and sync-rate constants.
- `struct seeprom_config` and `struct vpd_config` define persistent board configuration formats.
- `struct ahd_softc` is the main controller object containing bus-space handles, SCB data, pending queues, mode state, platform/bus hooks, enabled targets, timers/statistics, chip flags, command FIFOs, message buffers, DMA shared mappings, suspend state, identity strings, and user policy bits.

## Control Flow
The header is declarative but defines the objects moved through the AIC79xx core control flow. PCI probing identifies a chip through `ahd_pci_identity`, allocates an `ahd_softc`, parses SEEPROM/VPD/default configuration, initializes SCB DMA resources and sequencer-visible queues, then queues `struct scb` instances by filling `struct hardware_scb` and qinfifo entries.

Interrupt and completion flow is represented by `struct ahd_completion` and qoutfifo fields in `ahd_softc`; error recovery searches qinfifo/disconnect lists and can reset channels. Negotiation flow uses `ahd_devinfo`, per-target `ahd_tmode_tstate`, and `ahd_transinfo` to update sync width, offset, and PPR options.

## Dependencies
- Includes generated/register header `aic79xx_reg.h`.
- Relies on OSM-provided typedefs and platform structures such as bus-space tags/handles, DMA tags/maps, list macros, timers, and `ahd_platform_data`.
- Function declarations are implemented across AIC79xx core, PCI, OSM, and utility sources outside this listed subset.

## Integration Points
- Referenced by AIC79xx core/PCI/OSM files selected by `Kconfig.aic79xx` and the Makefile.
- Debug mask constants correspond to the `AIC79XX_DEBUG_MASK` Kconfig help.
- `ahd_pci_identity` supports PCI frontend matching; `aic7770_identity` declarations appear as shared legacy declarations but AIC79xx itself is PCI-focused in this subset.
- SEEPROM and VPD structures integrate board firmware configuration with runtime negotiation and termination policy.

## Risks
- Many structures are hardware ABI contracts; field order, size, and alignment are critical.
- Silicon bug flags encode required workarounds. Missing or wrong bug classification can corrupt queue, FIFO, reset, or packetized-transfer behavior.
- SCB residual and SG semantics are subtle: host and sequencer interpret flags such as `SG_FULL_RESID`, `SG_STATUS_VALID`, and last-segment markers differently.
- The header mixes initiator and target-mode concepts; target-mode compile options must keep structure references consistent.
- Generated register dependencies mean stale `aic79xx_reg.h` can desynchronize constants from core logic.

## Test/Build Signals
- Build validation requires generated or shipped `aic79xx_reg.h` and all OSM/core typedefs to be available.
- Configuration coverage should include debug on/off, register pretty-print on/off, and firmware generated headers.
- Runtime validation should exercise PCI probe, SCB allocation, tagged queueing, qinfifo/qoutfifo completion, negotiation changes, reset/error recovery, and SEEPROM/VPD parsing.
- Header changes require broad AIC79xx rebuilds because nearly every core module depends on these declarations.
