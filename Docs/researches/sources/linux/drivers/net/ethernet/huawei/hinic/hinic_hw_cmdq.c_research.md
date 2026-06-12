# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_cmdq.c

## Purpose

This file implements the HiNIC command queue transport used to send synchronous firmware/device commands through work queue elements and completion event queues. It owns command-buffer allocation, WQE formatting, doorbell writes, command completion handling, CMDQ context programming, and command queue teardown.

## Important APIs/Data Structures

- Public APIs are `hinic_alloc_cmdq_buf`, `hinic_free_cmdq_buf`, `hinic_cmdq_direct_resp`, `hinic_init_cmdqs`, and `hinic_free_cmdqs`.
- `struct hinic_cmdq` tracks one queue, its work queue, wrap state, doorbell base, spinlock, and per-producer-index completion/error slots.
- `struct hinic_cmdqs` aggregates all command queues, the DMA pool for 2 KB command buffers, saved WQs, and command queue page metadata.
- The file uses command WQE layouts from `hinic_hw_wqe.h`, context definitions from `hinic_hw_cmdq.h`, CEQ callbacks from `hinic_hw_eqs.h`, and management messages from `hinic_hw_mgmt.h`.

## Control Flow

- Callers allocate a DMA command buffer with `hinic_alloc_cmdq_buf`, fill it, set `cmdq_buf.size`, then call `hinic_cmdq_direct_resp`.
- `hinic_cmdq_direct_resp` validates input size and calls `cmdq_sync_cmd_direct_resp`, which reserves a WQE, records a stack completion and error pointer by producer index, formats a long command WQE, writes the WQE in big-endian order, rings the doorbell, and waits up to `CMDQ_TIMEOUT`.
- CEQ delivery enters `cmdq_ceq_handler`, which scans completed WQEs, distinguishes arm-bit WQEs from normal command WQEs via saved header data, completes synchronous waiters, clears HW busy state, releases WQEs, and rearms the CMDQ CEQ when needed.
- `hinic_init_cmdqs` creates the command DMA pool, allocates command WQs, initializes per-queue software state, writes CMDQ contexts to management firmware, registers the CEQ callback, and configures command depth.
- `hinic_free_cmdqs` unregisters the CEQ callback, frees per-queue completion arrays, releases WQs, and destroys the DMA pool.

## Dependencies

- Depends on Linux DMA pools, vmalloc, completions, spinlocks, memory barriers, and PCI device logging.
- Uses `hinic_wqs_cmdq_alloc/free`, `hinic_get_wqe`, `hinic_read_wqe`, `hinic_put_wqe`, and endian helpers for WQ storage.
- Uses `hinic_msg_to_mgmt` to write CMDQ and HW IO context state.
- Registers with `hinic_ceq_register_cb` for `HINIC_CEQ_CMDQ` completions.

## Integration Points

- `hinic_hw_io.c` initializes CMDQs after CEQs and doorbell BAR setup, then uses them to write SQ/RQ contexts.
- `hinic_hw_dev.c` and port/control paths indirectly use this transport through management and IO setup.
- The command queue completion path depends on the CEQ interrupt/tasklet infrastructure in `hinic_hw_eqs.c`.
- Doorbell format uses `HINIC_DB_CMDQ_TYPE` and `HINIC_CTRL_PATH` from the IO/header layer.

## Risks

- The synchronous command path stores stack addresses in `done` and `errcode`; timeout cleanup must win races with late CEQ completion.
- WQE ordering is hardware-sensitive: the first 8 bytes are deliberately written last, followed by doorbell barriers.
- Endianness conversion is required before hardware consumption and after reading status/completions.
- CMDQ rearming depends on correctly identifying the special arm command; mistakes can stall future completions.
- `write_qp_ctxts`-style callers rely on nonzero direct responses being treated as device errors.

## Test/Build Signals

- Build signal: this file must compile with the command WQE, WQ, EQ, IO, and management headers it includes.
- Initialization signal: `hinic_init_cmdqs` should successfully allocate WQs, register `HINIC_CEQ_CMDQ`, and set command depth.
- Runtime signal: command completion should clear busy bits, complete waiters, and keep WQ producer/consumer accounting balanced.
- Failure signal: command timeouts dump CEQ state through `hinic_dump_ceq_info`, making stalled completion delivery observable.
