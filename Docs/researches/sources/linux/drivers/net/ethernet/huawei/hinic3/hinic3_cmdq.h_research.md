# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_cmdq.h

## Purpose
`hinic3_cmdq.h` declares the third-generation HiNIC command queue ABI, state containers, and public command queue API. It is the header used by firmware-management clients to allocate command buffers and submit synchronous command queue messages.

## Important APIs/Data Structures
The command WQE ABI is represented by `struct cmdq_header`, `struct cmdq_lcmd_bufdesc`, `struct cmdq_status`, `struct cmdq_ctrl`, `struct cmdq_direct_resp`, `struct cmdq_completion`, `struct cmdq_wqe_scmd`, `struct cmdq_wqe_lcmd`, and `struct cmdq_wqe`; a `static_assert` fixes WQE size at 64 bytes. Runtime state includes `struct hinic3_cmd_buf`, `struct hinic3_cmd_buf_pair`, `struct hinic3_cmdq_cmd_info`, `struct hinic3_cmdq`, and `struct hinic3_cmdqs`. Enums define command queue type, enable status, and per-command state.

## Control Flow
The header defines the expected lifecycle: initialize command queues on a hardware device, allocate one or two DMA command buffers, fill them, submit with direct or detailed response, handle completions through CEQ, optionally flush/reinitialize during reset, then free buffers and command queues.

## Dependencies
It includes Linux DMA pool support, `hinic3_hw_intf.h`, and `hinic3_wq.h`. It relies on `struct hinic3_hwdev`, work queue helpers, and `struct hinic3_sge` from shared hinic3 headers.

## Integration Points
`hinic3_cmdq.c` implements the declared API. Other hinic3 modules use these declarations to communicate with firmware without knowing WQE layout details. CEQ management integrates through `hinic3_cmdq_ceq_handler`.

## Risks
The WQE structures are hardware-defined and use little-endian fields; ABI drift or compiler padding would break command execution. `cmd_infos` stores pointers to completion and response storage owned by the submitter, so implementation synchronization must obey the contract. The command queue supports up to `HINIC3_MAX_CMDQ_TYPES`, but only sync type is explicitly named in the enum.

## Test/Build Signals
Signals include successful compilation with the 64-byte static assertion, link resolution of command queue APIs, command buffer allocation/free tests, direct/detail management command success, CEQ completion handling, and reset flush behavior.
