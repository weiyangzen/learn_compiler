# Research: sources/linux/drivers/scsi/bfa/bfi.h

## Purpose
`bfi.h` defines the base BFA Firmware Interface shared message contract between host driver and adapter firmware. It covers common message headers, DMA address/SG formats, IOC messages and attributes, firmware image metadata, pre-boot config, message queues, physical port messages, ABLK, CEE, SFP, flash, diagnostics, PHY, and FRU message structures.

## Important APIs/Data Structures
- `struct bfi_mhdr_s` is the common mailbox/message header with class, opcode, and host-to-firmware or firmware-to-host tag fields.
- Header helpers include `bfi_fn_lpu()`, `bfi_mhdr_2_fn()`, `bfi_h2i_set()`, `bfi_i2h_set()`, and `BFA_I2HM()`.
- DMA/SG structures include `union bfi_addr_u`, `struct bfi_sge_s`, `struct bfi_alen_s`, and `struct bfi_sgpg_s`.
- `enum bfi_mclass` assigns firmware message classes for IOC, diag, flash, CEE, FCPORT, IOCFC, ABLK, UF, FCXP, LPS, RPORT, ITN, IOIM, TSKIM, port, SFP, PHY, and FRU.
- IOC definitions include H2I/I2H opcodes, `struct bfi_ioc_attr_s`, control request/reply structures, heartbeat, IOC state, firmware signature/image headers, and adapter property macros.
- `struct bfi_pbc_s` captures pre-boot port, boot LUN, and vport configuration.
- Later sections define packed message request/response structures for MSGQ, port stats/control, ABLK PCI function/config, CEE, SFP, flash, diagnostics, external PHY, and FRU.

## Control Flow
- Host code fills packed BFI request structs, sets message headers with the helper macros, points firmware to DMA buffers using `bfi_addr_u`/`bfi_alen_s`, and submits them through BFA mailbox or message queue code.
- Firmware replies with I2H opcodes, usually `BFA_I2HM(h2i_opcode)`, and status fields in the paired response structures.
- IOC enable/configuration uses control request/reply messages and heartbeat/state values to coordinate firmware readiness.
- Variable-data operations such as stats, flash, PHY, CEE, and FRU use DMA address/length pairs rather than embedding large payloads in mailbox messages.

## Dependencies
- Includes `bfa_defs.h` and `bfa_defs_svc.h` for BFA base types, manufacturing/VPD data, port config/stat/diag types, WWNs, MACs, and statuses.
- Uses Linux fixed-width integer and endian types provided by the larger kernel include context.
- `bfi_ms.h` extends this base header for multi-service FC initiator-specific messages.

## Integration Points
- BFA HAL modules consume these definitions to format firmware commands and parse firmware responses.
- `bfad_drv.h` stores `struct bfa_iocfc_cfg_s` and BFA objects whose internals use these BFI structures.
- `bfad_debugfs.c` depends on IOC firmware trace/stat offsets and IOC/bar helpers whose low-level contracts are described here.
- `bfad_bsg.c` exposes operations that ultimately map to flash, diag, PHY, CEE, ABLK, and FRU firmware messages declared here.

## Risks
- The file uses `#pragma pack(1)` around firmware ABI structs; layout, endian fields, and bitfields must match firmware exactly.
- Bitfield layout in `struct bfi_sge_s` depends on host endianness and is sensitive to compiler behavior.
- Integer macros for DMA segment counts and queue free counts assume sane request sizes and power-of-two queue depths.
- Firmware ABI changes require coordinated driver and firmware updates; silent layout drift would corrupt mailbox/DMA exchanges.
- Some constants define hardware memory offsets and register/message sizes; incorrect values can break debug, stats, or firmware boot interactions.

## Test/Build Signals
- Build coverage should catch missing dependent types and enum/struct name drift across BFA modules.
- ABI validation should compare struct sizes and offsets against firmware specifications, especially packed IOC, flash, diag, PHY, and FRU messages.
- Runtime signals include successful IOC enable/disable/getattr, heartbeat processing, message queue setup, stats retrieval, flash/diag/PHY/FRU operations, and correct endian behavior on supported architectures.
