# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_cmd.c

## Purpose
`hclge_comm_cmd.c` implements the shared HNS3 PF/VF command queue support. It allocates and programs command submission/completion rings, builds command descriptors, sends commands to firmware through MMIO tail/head registers, translates firmware return codes, queries firmware version and capabilities, and enables firmware compatibility features.

## Important APIs/data structures
- `hclge_comm_cmd_queue_init()` initializes command queue locks, PCI device pointers, descriptor counts, timeout, and DMA-backed CSQ/CRQ rings.
- `hclge_comm_cmd_init()` resets software ring indices, writes ring registers, clears command-disable state, queries version/capability, logs firmware version, and optionally enables compatibility features.
- `hclge_comm_cmd_send()` is the main exported synchronous command path.
- `hclge_comm_cmd_setup_basic_desc()` and `hclge_comm_cmd_reuse_desc()` initialize or re-arm `struct hclge_desc` with opcode, direction, interrupt, and write flags.
- `hclge_comm_cmd_uninit()` disables compatibility, blocks new commands, clears hardware command registers, and frees command descriptors.
- Capability mapping tables `hclge_pf_cmd_caps[]` and `hclge_vf_cmd_caps[]` translate firmware capability bits into `hnae3_ae_dev->caps`.

## Control flow
Initialization starts with `hclge_comm_cmd_queue_init()`, which allocates coherent descriptor rings for CSQ and CRQ. `hclge_comm_cmd_init()` then programs CSQ/CRQ base address, depth, head, and tail registers with `hclge_comm_cmd_init_regs()`. If no higher-priority reset is pending, it issues `HCLGE_OPC_QUERY_FW_VER` through `hclge_comm_cmd_query_version_and_capability()`, fills firmware/device version outputs, and populates capabilities either from defaults for V2 devices or from firmware bitmaps for newer devices. Finally, PFs and V3+ VFs attempt `hclge_comm_firmware_compat_config(..., true)`.

Command send flow is serialized by `csq.lock`. `hclge_comm_cmd_send()` rejects disabled queues, checks ring space, records the descriptor position, copies descriptors into the CSQ ring, writes the hardware tail register, waits for head advancement for synchronous commands, copies firmware-written descriptors back, converts `retval` to Linux errno, cleans the software head, calls optional trace hooks, and returns status.

Uninitialization disables firmware compatibility, marks `HCLGE_COMM_STATE_CMD_DISABLE`, waits for leftover firmware work, clears command MMIO registers under CSQ/CRQ locks, and releases coherent rings.

## Dependencies
This file depends on `hnae3.h` for device versions, capability bits, field helpers, and `struct hnae3_ae_dev`; on `hclge_comm_cmd.h` for descriptors, opcodes, ring structures, register offsets, and command flags; and on kernel DMA, PCI, spinlock, delay, bitmap, and endian APIs.

## Integration points
- All common command users, including RSS and TQP stats, rely on `hclge_comm_cmd_send()` and descriptor setup helpers.
- Device probe/reset code must call queue init before command init and command uninit during teardown/reset failure paths.
- Capability bits populated here gate features reported by `hnae3.h` helpers and debugfs capability output.
- Optional `hclge_comm_cmq_ops` trace hooks let PF/VF-specific code observe command send/receive descriptors.

## Risks
- Invalid hardware CSQ head values disable all further commands and rely on firmware watchdog recovery; this is correct defensive behavior but disruptive.
- Ring space logic leaves one descriptor empty; callers must pass valid `num` and cannot exceed available descriptors.
- Special opcodes return status in descriptor 0 rather than the last descriptor. Any missing opcode in `spec_opcode[]` can make error handling read the wrong return field.
- Firmware capability parsing is version-sensitive. V2 devices use defaults, so new feature assumptions must not bypass version/capability gates.
- `hclge_comm_cmd_send()` polls with microsecond delays up to opcode-specific timeout; long reset-trigger commands use a much larger timeout.

## Test/build signals
- Build signals include successful compilation of the common library and all callers using exported symbols.
- Runtime signals include probe logs for firmware version, absence of "failed to query version and capabilities", successful RSS/stat commands, and no "wrong cmd head" warnings.
- Fault paths can be exercised by reset flows, firmware command failures, and capability negotiation failures; error logs include firmware errno conversion and command queue cleanup mismatches.
