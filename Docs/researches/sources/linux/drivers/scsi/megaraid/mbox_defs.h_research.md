# Research: sources/linux/drivers/scsi/megaraid/mbox_defs.h

## Purpose

`mbox_defs.h` defines the firmware command constants and packed hardware ABI structures for mailbox-based MegaRAID controllers. It is shared by the mailbox low-level driver and the common management ioctl module so both kernel I/O and userspace management commands speak the same firmware packet format.

## Important APIs/Data Structures

- Mailbox command constants include logical reads/writes, passthrough, adapter inquiry, extended inquiry, 64-bit commands, and extended passthrough commands.
- Firmware feature constants cover maximum scatter-gather support, extended CDB support, random logical-drive deletion, BIOS private data, channel class queries, clustering, battery status, physical-drive states, logical-drive states, and cache/read/write policies.
- `mbox_t` is the core command/status handshake with fields for command, command ID, sector count, LBA, transfer address, logical drive, SG count, busy/status/poll/ack, and completed command IDs.
- `mbox64_t` extends mailbox commands with high/low transfer address fields and an embedded 32-bit mailbox.
- `int_mbox_t` is a compact internal-command mailbox representation.
- `mraid_passthru_t`, `mega_passthru64_t`, and `mraid_epassthru_t` model physical or logical SCSI passthrough packets.
- Inquiry and configuration structures include `mraid_pinfo_t`, `mraid_notify_t`, `mraid_inquiry3_t`, `mraid_adapinfo_t`, `mraid_ldrv_info_t`, `mraid_pdrv_info_t`, `mraid_inquiry_t`, and `mraid_extinq_t`.
- Disk layout structures include `adap_device_t`, `adap_span_40ld_t`, `adap_span_8ld_t`, `logdrv_param_t`, `logdrv_40ld_t`, `logdrv_8ld_span8_t`, `logdrv_8ld_span4_t`, `phys_drive_t`, and `disk_array_*`.
- `mbox_sgl64` and `mbox_sgl32` define firmware scatter-gather entries.

## Control Flow

This header defines the packet shapes used by runtime code:

1. Driver code fills a `mbox_t` or `mbox64_t` with command opcodes and DMA addresses.
2. For normal logical I/O, the mailbox points at scatter-gather descriptors.
3. For physical-device passthrough, the mailbox points at a `mraid_passthru_t` or `mraid_epassthru_t`.
4. Firmware writes status, command IDs, and inquiry/configuration data into the supplied DMA buffers.
5. Higher-level code interprets status constants and inquiry fields to build SCSI device maps and user-visible management responses.

## Dependencies

- Includes `linux/types.h` for fixed-width kernel integer types.
- Consumed by `mega_common.h` users indirectly through mailbox and ioctl headers.
- Directly included by `megaraid_ioctl.h`, `megaraid_mbox.h`, and `megaraid_mm.h`.
- Depends on firmware-defined packed layout, alignment expectations, and command semantics.

## Integration Points

- `megaraid_mbox.c` uses these definitions to allocate command control blocks, prepare SCSI passthrough packets, issue synchronous firmware commands, and parse inquiry responses.
- `megaraid_mm.c` uses the same mailbox and passthrough definitions when converting old userspace `mimd_t` packets into internal `uioc_t` packets.
- `megaraid_ioctl.h` embeds mailbox and passthrough types in management packet definitions.
- The constants overlap with legacy `megaraid.h`, but this header is the newer mailbox-driver version with cleaner type names.

## Risks

- Every structure is packed and mirrors firmware/user ABI expectations; changing type widths, field order, or array sizes would be unsafe.
- `mbox_t::xferaddr` is 32-bit even when 64-bit DMA is used; code must correctly use `mbox64_t` and firmware sentinel values.
- The 8LD and 40LD structures have different row/span sizes; using the wrong layout can corrupt interpreted configuration data.
- `mraid_adapinfo_t` documentation mentions fields not all present in the final struct, suggesting historical drift that readers must verify against the actual field list.
- Many constants have no enum typing, so accidental mixing of opcodes and subopcodes is easy.

## Test/Build Signals

- Compile-time signals are packed-struct warnings and type mismatches in mailbox/ioctl users.
- Runtime signals include successful product inquiry, inquiry3, max SG query, extended CDB query, channel class query, passthrough commands, and random-delete support probing.
- ABI validation should include 32-bit and 64-bit builds because userspace ioctl and DMA address handling are width-sensitive.
- Hardware or emulation testing must confirm that firmware accepts mailbox alignment and descriptor sizes defined here.
