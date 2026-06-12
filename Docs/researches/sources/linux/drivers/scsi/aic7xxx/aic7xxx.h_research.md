# Research: sources/linux/drivers/scsi/aic7xxx/aic7xxx.h

## Purpose

This header defines the OS-neutral core data model for the older AIC7xxx/AHC SCSI driver family. It declares chip capabilities, known silicon bugs, configuration flags, hardware SCB layout, DMA scatter/gather structures, target-mode state, transfer negotiation structures, SEEPROM format, core softc state, PCI/EISA identity structures, and public core function prototypes.

## Important APIs/Data Structures

- Macros such as `SCSIID_TARGET`, `SCB_GET_TARGET`, `SCB_GET_LUN`, `BUILD_TCL`, and `SCB_IS_SILENT` decode common SCSI and SCB fields.
- Constants define controller limits: `AHC_NUM_TARGETS`, `AHC_NUM_LUNS`, `AHC_MAXTRANSFER_SIZE`, `AHC_SCB_MAX`, `AHC_MAX_QUEUE`, and `AHC_TMODE_CMDS`.
- `ahc_chip`, `ahc_feature`, `ahc_bug`, and `ahc_flag` encode controller identity, capabilities, errata, and runtime configuration.
- `struct hardware_scb` mirrors the controller SCB format, including CDB/status/target data union, data pointer/count, SG pointer, control, SCSI ID, LUN, tag, rate, offset, and CDB storage.
- `struct scb`, `struct scb_data`, `struct ahc_dma_seg`, and `struct sg_map_node` represent host-side command, SCB pool, and DMA scatter/gather state.
- `struct ahc_transinfo`, `struct ahc_initiator_tinfo`, and `struct ahc_tmode_tstate` store negotiation state.
- `struct seeprom_config` documents the 32-word EEPROM layout and bit meanings.
- `struct ahc_softc` is the central adapter object.

## Control Flow

The header itself has no executable flow, but it defines the state machines used by implementation files: SCB lifecycle flags, target-mode event buffering, negotiation update types, queue algorithms, search actions for recovery, and initialization/free/reset prototypes. Implementations use this contract to allocate SCBs, queue commands, process interrupts, negotiate transfer settings, and recover from errors.

## Dependencies

It includes `aic7xxx_reg.h` for hardware register bit definitions and expects the OS module to provide bus-space, DMA, platform-data, and I/O context types before inclusion. Some target-mode definitions depend on CAM types when `AHC_TARGET_MODE` is enabled.

## Integration Points

This file is the central include for AHC implementation files and the 93cx6 SEEPROM helper. PCI and EISA front ends use the identity and setup prototypes. OS-specific layers supply `struct ahc_platform_data` and `struct scb_platform_data` and call the declared core functions.

## Risks

The packed hardware SCB layout must stay exactly aligned with sequencer firmware expectations. Scatter/gather length and address bit packing are constrained by 24-bit length fields. Many feature and bug flags are combined bitmasks; incorrect combinations can enable invalid workarounds or miss required ones. The SEEPROM layout contains reused bits across board generations, so parsing code must consider chip type and board family.

## Test/Build Signals

Build signals include all AHC source files compiling with the same type contract and no missing register definitions. Runtime signals include correct SCB DMA layout, stable queueing at `AHC_MAX_QUEUE`, valid target/LUN decoding, correct SEEPROM parsing, transfer negotiation, and successful attach/reset/recovery for supported AIC7xxx chips.
