# Research: sources/linux/drivers/message/fusion/lsi/mpi_cnfg.h

## Purpose

This header defines the LSI Fusion-MPT MPI configuration message ABI and the configuration page layouts used by host drivers, BIOS code, and management utilities. It is a wire-format contract rather than executable logic: callers build `MSG_CONFIG` requests, select a page type/address/action, and exchange fixed-layout page structures with the IOC firmware.

## Important APIs/Data Structures

- `CONFIG_PAGE_HEADER`, `CONFIG_PAGE_HEADER_UNION`, and `CONFIG_EXTENDED_PAGE_HEADER` describe normal and extended config pages, including page version, length, page number, page type, extended page length, and extended page type.
- `MSG_CONFIG` and `MSG_CONFIG_REPLY` are the central request/reply messages. `Action`, `Header`, `PageAddress`, `PageBufferSGE`, `ExtPageLength`, and `ExtPageType` define what page is read or written and where the DMA payload lives.
- Page/action constants include `MPI_CONFIG_ACTION_PAGE_HEADER`, `MPI_CONFIG_ACTION_PAGE_READ_CURRENT`, `MPI_CONFIG_ACTION_PAGE_WRITE_CURRENT`, `MPI_CONFIG_ACTION_PAGE_DEFAULT`, `MPI_CONFIG_ACTION_PAGE_WRITE_NVRAM`, `MPI_CONFIG_ACTION_PAGE_READ_DEFAULT`, and `MPI_CONFIG_ACTION_PAGE_READ_NVRAM`.
- Page type constants cover IO Unit, IOC, BIOS, SCSI Port, SCSI Device, FC Port, FC Device, LAN, RAID Volume, Manufacturing, RAID PhysDisk, Inband, and Extended pages. Extended page types cover SAS IO Unit, SAS Expander, SAS Device, SAS PHY, Log, and Enclosure.
- Page-address helper masks define how callers encode the same `PageAddress` field for SCSI, FC, RAID physical disk, SAS expander, SAS device, SAS PHY, and SAS enclosure addressing.
- The file defines many firmware page structs: `CONFIG_PAGE_MANUFACTURING_0` through `_10`, `CONFIG_PAGE_IO_UNIT_0` through `_4`, `CONFIG_PAGE_IOC_0` through `_6`, BIOS pages, SCSI port/device pages, FC port/device pages, RAID volume/physical disk pages, LAN pages, `CONFIG_PAGE_INBAND_0`, SAS IO Unit/Expander/Device/PHY/Enclosure pages, and `CONFIG_PAGE_LOG_0`.
- Several page structs use compile-time default array sizes of one, such as `MPI_MAN_PAGE_2_HW_SETTINGS_WORDS`, `MPI_FC_PORT_PAGE_3_ENTRY_MAX`, `MPI_SAS_IOUNIT1_PHY_MAX`, and `MPI_LOG_0_NUM_LOG_ENTRIES`; comments require host code to use runtime page lengths/counts instead of assuming those one-entry declarations are complete.

## Control Flow

- A consumer first requests page metadata with `MPI_CONFIG_ACTION_PAGE_HEADER`, using `Header.PageType`, `Header.PageNumber`, optional `ExtPageType`, and a page-specific `PageAddress`.
- For reads, the consumer allocates a buffer matching the returned page length, fills `PageBufferSGE`, and issues `READ_CURRENT`, `READ_DEFAULT`, or `READ_NVRAM`. The reply status and page header indicate the firmware result and actual page metadata.
- For writes, the consumer populates the relevant page struct and issues `WRITE_CURRENT` or `WRITE_NVRAM`; page attributes such as read-only, changeable, persistent, and read-only-persistent constrain whether the write is meaningful.
- Normal pages use `CONFIG_PAGE_HEADER`; SAS and log/enclosure extended pages use `CONFIG_EXTENDED_PAGE_HEADER` and the extended page type namespace.
- Variable-length pages are handled by reading the header/count fields first, then sizing the actual transfer from `Header.PageLength`, `ExtPageLength`, `NumPhys`, `NumLogEntries`, or similar runtime fields.

## Dependencies

- The file depends on base MPI scalar and pointer aliases such as `U8`, `U16`, `U32`, `U64`, and `MPI_POINTER`, which are defined by the broader MPI header set.
- DMA scatter-gather fields use `SGE_IO_UNION`, so the config path depends on the common MPI SGE definitions.
- Several constants reuse protocol definitions from other MPI headers, for example FC port protocol flag values derived from `MPI_PORTFACTS_PROTOCOL_*`.
- SAS page comments intentionally point to `mpi_sas.h` for `DeviceInfo` and attached-device-info bit meanings, while this file owns the config page transport and page-local flags.
- The version history in this file and `mpi_history.txt` is part of the compatibility contract, because many page versions changed as fields and flags were added.

## Integration Points

- Fusion-MPT host drivers use this header when discovering adapter capabilities, persistent mappings, boot preferences, RAID state, FC/SCSI/SAS topology, and manufacturing/VPD information.
- Firmware configuration management integrates through `MSG_CONFIG`, with `MsgContext` correlating asynchronous replies and `IOCStatus`/`IOCLogInfo` reporting firmware-level failures.
- BIOS and boot flows integrate through IO Unit and BIOS pages, including boot-device forms for adapter order, adapter number, PCI address, PCI slot, FC WWN, SAS WWN, and enclosure slot.
- RAID management integrates through IOC, RAID volume, RAID physical disk, hot spare, and manufacturing-page policy structures.
- SAS discovery and enclosure tooling integrates through extended SAS IO Unit, Expander, Device, PHY, Enclosure, and Log pages.

## Risks

- This file encodes on-the-wire layouts. Reordering fields, changing scalar widths, or allowing compiler padding assumptions to leak into serialization would break firmware compatibility.
- Page versions are significant. A consumer that ignores `*_PAGEVERSION`, `Header.PageLength`, or `ExtPageLength` can misinterpret older or newer firmware pages.
- Bit masks and shifts overlap by design within packed fields. Incorrect mask/shift use in `PageAddress`, flags, link rates, or boot-device forms can query or modify the wrong target.
- Variable-length one-entry arrays are easy to misuse. Code must allocate and bounds-check using the runtime page length/count rather than `sizeof(struct)` alone.
- Some defines are obsolete or aliases for compatibility; removing them can break older users even when newer names exist.
- Read-only and persistent attributes matter. Treating a page as writable without checking its attribute may produce firmware errors or unexpected NVRAM changes.

## Test/Build Signals

- Build signal: any C translation unit including the MPI header set must compile with these declarations and the required base types/SGE definitions available.
- ABI signal: `sizeof`/offset checks against the documented offset comments are useful for critical request, reply, and page structs.
- Runtime signal: successful config header reads followed by correctly sized page reads for normal and extended pages validate the main control path.
- Compatibility signal: firmware replies should report matching or intentionally handled page versions for pages such as Manufacturing Page 4, IOC Page 6, FC Port Page 1, RAID Volume Page 0, and SAS Device Page 0.
- Failure signal: `IOCStatus` and `IOCLogInfo` in `MSG_CONFIG_REPLY` are the primary indicators for unsupported page types, invalid page addresses, rejected writes, or buffer sizing mistakes.
