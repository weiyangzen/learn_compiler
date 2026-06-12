# Research: sources/linux/drivers/vdpa/solidrun/snet_ctrl.c

## Purpose
This file implements the SolidRun SNET control-plane protocol used to send lifecycle commands to the DPU and read VQ state from it.

## Important APIs/Data Structures
Public functions are `snet_ctrl_clear`, `snet_destroy_dev`, `snet_read_vq_state`, `snet_suspend_dev`, and `snet_resume_dev`. Local control structures `snet_ctrl_reg_op`, `snet_ctrl_reg_ctrl`, and `snet_ctrl_regs` describe the BAR-backed operation, control, and data registers. Opcodes include DESTROY, READ_VQ_STATE, SUSPEND, and RESUME.

## Control Flow
For config version 2 and newer, payload reads call `snet_ctrl_read_from_dpu`: wait for an empty control register, write requested word count and opcode/VQ index under spinlock, read ready chunks, detect control errors, clear chunk-ready bits, and wait for DPU completion. Payload-free messages call `snet_send_ctrl_msg`, which writes the opcode, waits for an ACK via chunk-ready, checks error bits, clears the ACK, and waits for opcode clearing. Older config versions use `snet_send_ctrl_msg_old`, which only waits for opcode register clearing.

## Dependencies
The file depends on `snet_vdpa.h`, BAR accessor helpers, `readx_poll_timeout`, SNET config version negotiation, and mutex/spinlock fields inside `struct snet`.

## Integration Points
`snet_main.c` calls this layer for reset/destroy, VQ state reads, suspend, and resume operations in its `vdpa_config_ops`. The protocol offsets are supplied by the PF-read SNET config in `struct psnet`.

## Risks
The protocol is timeout-sensitive and depends on DPU-side bit semantics. Version 1 fallback cannot transfer VQ state, so non-initial state setting/getting is limited for older configs. Lock ordering matters because mutex serializes commands and spinlock serializes register writes within a command.

## Test/Build Signals
Runtime warnings identify timeouts waiting for previous control data, ACKs, data chunks, or DPU completion. `-EOPNOTSUPP` from VQ-state reads indicates config version below 2.
