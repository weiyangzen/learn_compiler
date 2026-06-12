# Research: sources/linux/include/scsi/sas.h

## Purpose
`sas.h` defines SAS protocol constants and packed wire-format structures shared by libsas, SAS transport code, and low-level drivers. It covers device/protocol enums, SMP functions, SSP frames, SATA FIS wrappers, TMFs, primitives, and discovery responses.

## Important APIs/Data Structures
- Address and protocol constants include `SAS_ADDR_SIZE`, `HASHED_SAS_ADDR_SIZE`, SMP request/response opcodes, SSP frame types, TMF codes, and response codes.
- Enums define OOB modes, SAS device types, SAS protocol masks, phy control functions, SAS primitives, open-reject reasons, GPIO register types, and data-present values.
- Packed wire structs include `dev_to_host_fis`, `host_to_dev_fis`, `sas_identify_frame`, `ssp_frame_hdr`, `ssp_response_iu`, `ssp_command_iu`, `xfer_rdy_iu`, `ssp_tmf_iu`, `report_general_resp`, `discover_resp`, and `report_phy_sata_resp`.
- SMP response wrappers are `smp_rg_resp`, `smp_disc_resp`, and `smp_rps_resp`.

## Control Flow
This file does not implement executable flow. It defines the packet layouts and symbolic values that discovery, SMP, SSP, and SATA-tunneled command paths parse and produce. Byte-order conditional definitions make bitfield interpretation architecture-specific while preserving wire layout.

## Dependencies
The header depends on Linux integer types and byte-order definitions. Higher layers depend on it to interpret SAS wire data without pulling in SCSI device or host infrastructure.

## Integration Points
`libsas.h` consumes the device/protocol enums and response structures for topology discovery and task completion. `scsi_transport_sas.h` uses `sas_identify`-related protocol values for sysfs-visible phys, ports, and rphys. SATA support uses the FIS structures for STP/ATA tunneling.

## Risks
Packed bitfield layouts are architecture-sensitive, and the header explicitly errors if bitfield order is unknown. Any change to enum values or wire struct layout can break protocol parsing, discovery, or ABI expectations. Some comments point to matching descriptions in implementation files, so enum additions require synchronized updates elsewhere.

## Test/Build Signals
Build signals include successful compilation on both little- and big-endian configurations. Runtime signals include correct SMP DISCOVER/REPORT GENERAL parsing, SSP response and sense data extraction, SATA FIS interpretation, and SAS address handling.
