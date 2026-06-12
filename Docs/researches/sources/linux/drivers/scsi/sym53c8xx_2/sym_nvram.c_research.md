# Research: sources/linux/drivers/scsi/sym53c8xx_2/sym_nvram.c

## Purpose
`sym_nvram.c` reads optional adapter NVRAM or PA-RISC firmware configuration for Symbios 53C8XX controllers and applies those settings to host and target control blocks. It supports Symbios 24C16 EEPROM format, Tekram 24C16 or 93C46 EEPROM formats, and PA-RISC PDC initiator data when configured.

## Important APIs/Data Structures
- `sym_nvram_setup_host()` applies controller-wide settings such as parity, host ID, verbose logging, scan ordering, avoid-bus-reset, PA-RISC sync factor, width, and bus mode.
- `sym_nvram_setup_target()` applies per-target settings for tags, disconnect, boot/lun scanning, sync period, and width.
- `sym_read_nvram()` probes Symbios, Tekram, then PA-RISC firmware data and sets `struct sym_nvram.type`.
- `sym_nvram_type()` returns a display string for the detected configuration source.
- `sym_read_S24C16_nvram()` bit-bangs a 24C16 serial EEPROM through GPIO0/GPIO1.
- `sym_read_T93C46_nvram()` and `T93C46_Read_Data()` bit-bang Tekram 93C46 EEPROM access through GPIO0/GPIO1/GPIO2/GPIO4.
- Optional debug display functions dump parsed Symbios or Tekram data under `SYM_CONF_DEBUG_NVRAM`.

## Control Flow
Host setup switches on `nvram->type`. Symbios data can disable parity, set initiator ID, increase verbosity, request high-to-low scan ordering, and avoid bus reset. Tekram data sets the initiator ID. PA-RISC data can override initiator ID, minimum sync factor, maximum width, and bus signaling mode.

Target setup dispatches by NVRAM format. Symbios target entries can disable tags and disconnect, disable boot or LUN scanning, and set period/width from stored fields. Tekram entries enable tags, disconnect, sync negotiation, and wide transfer from bit flags and lookup tables.

NVRAM probing first reads the Symbios 24C16 region at `SYMBIOS_NVRAM_ADDRESS`, validates signature, trailer, byte count, and checksum. If that fails, it reads Tekram data from a device-dependent 24C16 offset or 93C46 EEPROM and verifies the Tekram checksum. If both fail, PA-RISC firmware is queried where available.

## Dependencies
- `sym_glue.h` and `sym_nvram.h` for register access, device metadata, NVRAM layouts, and host/target structures.
- GPIO and MMIO register helpers from the Symbios core: `INB()` and `OUTB()` access `nc_gpreg`, `nc_gpcntl`, and `nc_mbox1`.
- Linux PCI IDs for choosing Tekram EEPROM access mode.
- Optional `CONFIG_PARISC` PDC functions and hardware path APIs.

## Integration Points
- Called during adapter attach after hardware identification and before normal target negotiation policy is finalized.
- Writes into `struct sym_hcb` and `struct sym_tcb` fields defined by `sym_hipd.h`.
- Feeds user-visible adapter identification through `sym_nvram_type()`.
- Debug dumps use `sym_name(np)` and driver logging wrappers from the Symbios glue layer.

## Risks
- EEPROM access is timing-sensitive bit banging over general-purpose registers; preserving and restoring `GPREG`/`GPCNTL` is essential.
- Symbios and Tekram checksums are the main protection against misinterpreting random EEPROM contents as policy.
- Target setup directly changes tag, scan, sync, and width limits; bad NVRAM can reduce device discovery or negotiate unsafe transfer modes.
- The optional write path is guarded by `SYM_CONF_NVRAM_WRITE_SUPPORT` and contains a loop variable reference that would need scrutiny if that configuration is enabled.
- This file depends on exact struct packing/layout from `sym_nvram.h`; changing those layouts changes checksum coverage and EEPROM offsets.

## Test/Build Signals
- Build coverage should include `SYM_CONF_NVRAM_SUPPORT` enabled and disabled, `SYM_CONF_DEBUG_NVRAM`, and PA-RISC/non-PA-RISC configurations.
- Probe logs or debug dumps should indicate "Symbios NVRAM", "Tekram NVRAM", "PA-RISC Firmware", or "No NVRAM" through `sym_nvram_type()`.
- Hardware validation should cover adapters with no EEPROM, Symbios 24C16, Tekram 24C16, Tekram 93C46, and checksum-failure cases.
- Behavioral validation should confirm that per-target queue tags, disconnect, scan-LUN policy, sync period, and wide negotiation reflect NVRAM data.
