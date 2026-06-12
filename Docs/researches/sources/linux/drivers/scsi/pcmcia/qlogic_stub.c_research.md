# Research: sources/linux/drivers/scsi/pcmcia/qlogic_stub.c

## Purpose
`qlogic_stub.c` is the PCMCIA glue driver for Qlogic FAS SCSI controller cards. It allocates PCMCIA resources, performs card-specific setup, creates a SCSI host around the shared `qlogicfas408` core, and registers a product-ID table.

## Important APIs/Data Structures
- `qlogicfas_driver_template` binds the core FAS408 callbacks for info, queuecommand, abort, host reset, and BIOS parameters.
- `scsi_info_t` stores the PCMCIA device, SCSI host, and manufacturer ID.
- `qlogic_detect()` sets up the chip, allocates a host with `qlogicfas408_priv`, requests IRQ, adds the host, and scans.
- `qlogic_config()` loops PCMCIA configs, enables the device, applies selected manufacturer ATA-command quirks, and handles 16- vs 32-byte I/O windows.
- `qlogic_ids` lists supported Qlogic-compatible PCMCIA cards.

## Control Flow
Probe allocates `scsi_info_t`, sets configuration flags, and calls `qlogic_config()`. Configuration validates an I/O window, requires an IRQ, enables the device, applies manufacturer-specific register writes for Macnica/Pioneer-like cards, chooses the core base address, and delegates to `qlogic_detect()`. Release removes the SCSI host, frees IRQ, disables the card, and drops the host. Resume re-enables the card, repeats quirks, and calls the core host reset.

## Dependencies
The file depends on PCMCIA core APIs, Linux I/O/interrupt APIs, SCSI mid-layer APIs, and `../qlogicfas408.h` for core setup, interrupt handler, private state, and SCSI callbacks.

## Integration Points
The `pcmcia_driver` named `qlogic_cs` binds product IDs to probe/remove/resume. Core integration is through `qlogicfas408_get_chip_type()`, `qlogicfas408_setup()`, `qlogicfas408_ihandl()`, and the template callbacks.

## Risks
- `info->manf_id` is tested but not assigned in the shown probe/config path, so manufacturer quirks may be ineffective unless populated elsewhere by PCMCIA infrastructure.
- `qlogic_resume()` calls `qlogicfas408_host_reset(NULL)`, described as ugly in the source, which may rely on global core state.
- IRQ and host resources must be unwound precisely after partial failures.

## Test/Build Signals
Build success requires `qlogicfas408` core symbols and PCMCIA/SCSI support. Runtime success is indicated by chip-type detection, IRQ allocation, host registration, scan results, and working resume reset.
