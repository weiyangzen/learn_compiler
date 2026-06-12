# Research: sources/linux/drivers/infiniband/hw/vmw_pvrdma/pvrdma_cmd.c

## Purpose
This file implements the synchronous command path from the Linux driver to the paravirtual RDMA device. It copies command requests into the shared command slot, rings the device request register, waits for a response interrupt, and validates response opcodes.

## Important APIs/Data Structures
The exported API is `pvrdma_cmd_post(struct pvrdma_dev *dev, union pvrdma_cmd_req *req, union pvrdma_cmd_resp *resp, unsigned resp_code)`. It uses `dev->cmd_slot`, `dev->resp_slot`, `dev->cmd_lock`, `dev->cmd_sema`, and `dev->cmd_done`. `PVRDMA_CMD_TIMEOUT` is 10000 ms.

## Control Flow
`pvrdma_cmd_post()` serializes commands with `cmd_sema`, copies the request under `cmd_lock`, reinitializes the completion, writes `PVRDMA_REG_REQUEST`, issues a memory barrier, and checks `PVRDMA_REG_ERR`. If a response is expected, `pvrdma_cmd_recv()` waits for `cmd_done`, copies the response slot, and checks `resp->hdr.ack` against the expected response code.

## Dependencies
It depends on the shared device region and interrupt handler in `pvrdma_main.c`, which completes `cmd_done` on response interrupts. Register helpers come from `pvrdma.h`; command layouts come from `pvrdma_dev_api.h`.

## Integration Points
Object creation/destruction and query/modify verbs across CQ, QP, SRQ, MR, PD, GID binding, and port paths all call `pvrdma_cmd_post()`.

## Risks
Command progress relies on interrupt delivery and a single outstanding command. Interrupted waits are reported as timeout-like `-ETIMEDOUT`. If the device writes an unexpected ack, callers see `-EFAULT`.

## Test/Build Signals
Build checks include the `BUILD_BUG_ON()` that command request size matches `pvrdma_cmd_modify_qp`. Runtime signals are successful command completions during probe and verbs object operations, plus timeout warnings when response interrupts fail.
