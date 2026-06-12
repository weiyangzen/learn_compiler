# Research: sources/linux/drivers/scsi/qla2xxx/qla_tmpl.h

## Purpose
This header describes the qla27xx firmware dump template binary format consumed by `qla_tmpl.c`. It defines the template header, all supported entry opcodes, capture flags, driver flags, and per-entry payload layouts.

## Important APIs/data structures
The central structures are `qla27xx_fwdt_template` and `qla27xx_fwdt_entry`. The template header carries template type, entry offset, template size, entry count, timestamp, checksum, driver info, saved state, and firmware version words. The entry union describes register, PCI, RAM, queue, FCE, RISC-control, host-buffer, remote-register, PCI-config, conditional, and PEP register operations.

## Control flow
The header has no runtime control flow, but its `ENTRY_TYPE_*` values drive the dispatcher in `qla_tmpl.c`. Each entry begins with a common header containing type, size, capture flags, and driver flags. The executor advances by `hdr.size`, interprets the union member matching `hdr.type`, and may set `DRIVER_FLAG_SKIP_ENTRY` when a requested capture item is unavailable or unsupported.

## Dependencies
It depends on Linux fixed-width types, little-endian kernel types, `offsetof`, `BIT_0`, and qla2xxx register structure names such as `device_reg_24xx`. The exact field encodings are coupled to qla27xx firmware template generation and the execution logic in `qla_tmpl.c`.

## Integration points
The constants are consumed directly by `qla27xx_find_entry()` dispatch. Queue type values select request, response, ATIO, and shadow pointer capture. RAM area and host-buffer type constants map template requests onto fields in `qla_hw_data`, including FCE, EFT, exchange offload, and extended login buffers.

## Risks
This is a firmware ABI description. Changing packing, entry sizes, enum values, or field endian types breaks dump template compatibility. The flexible buffer entry must be bounded by `hdr.size` when consumed. Any new opcode must be added in sorted dispatch order in `qla_tmpl.c`, because lookup walks until `list->type < type` is false.

## Test/build signals
Build signals are clean compilation of `qla_tmpl.c` and no type/offset mismatches. Runtime signals are valid firmware dump template checksum/header verification, correct calculated dump sizes, skipped-entry flags only for unavailable resources, and successful capture for every supported entry type on hardware or simulation.
