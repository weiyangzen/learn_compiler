# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_hw_intf.h

## Purpose
Defines the common management firmware ABI shared by configuration, communication, mailbox, and service discovery code. It contains module IDs, command IDs, message headers, command payloads, reset bits, global attributes, and service type identifiers.

## Important APIs/Data Structures
`struct mgmt_msg_head` prefixes command payloads with status/version. `struct mgmt_msg_params` describes mailbox input/output buffers and timeout. `mgmt_msg_params_init_default()` initializes symmetric in/out commands. `enum mgmt_mod_type`, `enum cfg_cmd`, and `enum comm_cmd` identify firmware modules and commands. Payload structs cover device capability, MSI-X control, reset, feature negotiation, global attributes, service state, DMA attributes, CEQ control, WQ page size, root context, CMDQ context, resource clear, time sync, BDF info, and firmware version.

## Control Flow
No runtime flow is implemented beyond the inline params initializer. Command wrappers allocate one of these structs, set command-specific fields, send it through mailbox, then inspect `head.status` and output fields.

## Dependencies
Depends on Linux bit and type definitions. It is included by most hardware and NIC configuration files, and its payload layout must match firmware exactly.

## Integration Points
`hinic3_hw_cfg.c` uses `cfg_cmd_dev_cap`; `hinic3_hw_comm.c` uses COMM command payloads; `hinic3_eqs.c` uses CEQ control payloads; `hinic3_hwdev.h` uses `COMM_MAX_FEATURE_QWORD` and service types.

## Risks
Structure packing/alignment is implicit C layout; firmware ABI changes require matching updates. Status constants are interpreted by higher layers, so overlapping or missing status handling can cause incorrect error translation.

## Test/Build Signals
Successful management command exchange during probe is the main runtime signal. Build warnings about structure initializers or missing enum values would indicate ABI/header drift.
