# Research: sources/linux/drivers/scsi/megaraid/megaraid_sas_fusion.h

## Purpose

`megaraid_sas_fusion.h` defines the Fusion MegaRAID hardware/software contract used by the driver. It contains constants, MPI2-compatible request/reply frame layouts, MegaRAID RAID context formats, RAID map formats, driver-local Fusion context state, stream/load-balance metadata, task-management messages, snapdump/debug structures, and exported Fusion function prototypes.

## Important APIs And Data Structures

- `struct RAID_CONTEXT` is the older MegaRAID RAID context embedded at offset `0x60` of an MPI2 RAID SCSI I/O frame. It carries region lock fields, target id, status, RAID flags, config sequence, span/arm, and SGE count.
- `struct RAID_CONTEXT_G35` is the Ventura/G35-era RAID context variant. It uses packed bitfields and routing flags for CPU selection, sequence-number enablement, stream detection, cache bypass, set divert, and flow-specific peer/RMW/R5/6 data.
- `union RAID_CONTEXT_UNION` lets the I/O frame expose either RAID context format.
- `struct MPI2_RAID_SCSI_IO_REQUEST` is the DMA-visible command frame for Fusion SCSI, LD, system-PD, passthrough, and task-management operations. It contains CDB storage, EEDP fields, control flags, LUN, RAID context, and inline/flexible SGL storage.
- `union MEGASAS_REQUEST_DESCRIPTOR_UNION` and `union MPI2_REPLY_DESCRIPTORS_UNION` define the posted request descriptor and consumed reply descriptor formats.
- RAID map structures include firmware forms (`MR_FW_RAID_MAP`, `MR_FW_RAID_MAP_EXT`, `MR_FW_RAID_MAP_DYNAMIC`) and the driver-normalized form (`MR_DRV_RAID_MAP`, `MR_DRV_RAID_MAP_ALL`). Supporting types include `MR_LD_RAID`, `MR_LD_SPAN_MAP`, `MR_SPAN_BLOCK_INFO`, `MR_ARRAY_INFO`, `MR_DEV_HANDLE_INFO`, and descriptor-table metadata.
- `struct IO_REQUEST_INFO` is the shared per-I/O planning object passed from Fusion command construction to fast-path RAID calculations.
- `struct megasas_cmd_fusion` stores one Fusion command slot: request frame, chain/SGL frame, sense buffer, SCSI command pointer, descriptor pointer, indexes, RAID-1 fast-path state, completion, PD interface, and completion status.
- `struct fusion_context` owns per-adapter Fusion resources and feature state: command list, request/reply DMA buffers, RDPQ tracker, map buffers, load-balance and uneven-span memory, stream detection, IOC init frame, queue sizing, and offload flags.

## Control Flow

This header is declarative, but it shapes the runtime flow. During initialization, `fusion_context` fields are allocated and then used to build `MPI2_IOC_INIT_REQUEST`, request frame pools, reply descriptor queues, RAID maps, and command slots. During map synchronization, firmware map structures are filled by DCMDs and converted into `MR_DRV_RAID_MAP_ALL`. During SCSI I/O, `IO_REQUEST_INFO` and `MR_LD_RAID` drive `RAID_CONTEXT` or `RAID_CONTEXT_G35` population inside `MPI2_RAID_SCSI_IO_REQUEST`. Commands are posted through `MEGASAS_REQUEST_DESCRIPTOR_UNION`, and completions are read from `MPI2_REPLY_DESCRIPTORS_UNION`.

The header also provides small inline helpers for Ventura SGE count and stream-detection flag manipulation: `set_num_sge()`, `get_num_sge()`, `SET_STREAM_DETECTED`, `CLEAR_STREAM_DETECTED`, and `is_stream_detected()`. These helpers encode and decode fields that are split across bytes in `RAID_CONTEXT_G35`.

## Dependencies

The header assumes Linux kernel integer, endian, DMA, list, completion, atomic, and flexible-array support are available through the including C files and surrounding kernel headers. It forward-declares `struct megasas_register_set` and `struct megasas_instance` while relying on `megaraid_sas.h` for the full adapter definition in implementation files.

Layout correctness depends on kernel helpers/macros such as `DECLARE_FLEX_ARRAY`, `TRAILING_OVERLAP`, `static_assert`, `offsetof`, endian typedefs like `__le16`/`__le32`/`__le64`, and architecture bitfield ordering macros. The structures are hardware-facing, so padding, packing, and endian annotations are part of the ABI.

## Integration Points

- `megaraid_sas_fp.c` consumes RAID map types, `IO_REQUEST_INFO`, RAID context definitions, span/load-balance structures, and constants such as `MR_DEVHANDLE_INVALID`, `MAX_LOGICAL_DRIVES_EXT`, and RAID context span/arm masks.
- `megaraid_sas_fusion.c` consumes nearly every command, descriptor, SGL, IOC init, task-management, RDPQ, stream-detection, and `fusion_context` definition.
- The broader MegaRAID driver uses the prototypes at the end of the file for Fusion lifecycle and map operations: `megasas_free_cmds_fusion()`, `megasas_ioc_init_fusion()`, `megasas_get_map_info()`, `megasas_sync_map_info()`, `megasas_release_fusion()`, `megasas_reset_reply_desc()`, `megasas_check_mpio_paths()`, and `megasas_fusion_ocr_wq()`.
- Firmware integration is encoded through DCMD opcodes, MPI2 function codes, request/reply descriptor flags, IOC init fields, task-management response codes, EEDP flags, NVMe SGL/PRP flags, and reset write-sequence values.

## Risks

- Hardware-visible structs mix endian fields, native fields, bitfields, unions, flexible arrays, and packed overlays. Small layout changes can silently break firmware communication.
- Bitfield definitions are conditional on `__BIG_ENDIAN_BITFIELD`; any new fields must preserve both endian layouts.
- `MR_FW_RAID_MAP_ALL` and `MR_DRV_RAID_MAP_ALL` use `TRAILING_OVERLAP` and `static_assert` to preserve legacy flexible-array access. Misunderstanding those overlays can lead to incorrect allocation sizes or invalid offsets.
- `RAID_CONTEXT_G35` stores SGE count and stream detection in shared bytes. Callers must clear or preserve the upper byte correctly before `set_num_sge()` and stream macros are used.
- Constants encode hardware limits such as MSI-X queue count, RDPQ chunking, span depth, row size, LD count, PD count, and map size variants. Raising one limit without auditing dependent arrays in `fusion_context` and map structures risks overflow.
- Several comments contain historical constraints, such as same-4GB allocation requirements and RAID map descriptor semantics, that are enforced in implementation rather than by type safety.

## Test And Build Signals

- Compile-time `static_assert` checks for RAID map overlay offsets are important build signals; failures indicate ABI layout drift.
- Good build coverage should include big-endian bitfield paths where possible, because RAID context and map capability fields have explicit endian-dependent layouts.
- Runtime validation is indirect: IOC Init must accept the frame layout, reply descriptors must complete with valid SMIDs, RAID map validation must accept firmware-provided sizes, and fast-path I/O must produce correct `RAID_CONTEXT`/`RAID_CONTEXT_G35` fields.
- Tests that stress maximum queue count, RDPQ chunk boundaries, maximum LD/PD counts, extended dynamic maps, large SGL chains, NVMe PRPs, T10 PI/EEDP CDBs, and task-management replies are the best signals that these declarations match implementation and firmware expectations.
