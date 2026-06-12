# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_eqs.c

## Purpose

This file implements HiNIC asynchronous and completion event queues. It allocates DMA-backed EQ pages, programs EQ registers, requests MSI-X interrupts, dispatches AEQ and CEQ callbacks, updates consumer indices, and dumps queue state for diagnostics.

## Important APIs/Data Structures

- Callback APIs are `hinic_aeq_register_hw_cb`, `hinic_aeq_unregister_hw_cb`, `hinic_ceq_register_cb`, and `hinic_ceq_unregister_cb`.
- Lifecycle APIs are `hinic_aeqs_init/free` and `hinic_ceqs_init/free`.
- `struct hinic_eq` represents one queue with type, qid, length, page layout, wrap bit, MSI-X entry, DMA pages, and either work item or tasklet state.
- AEQ callbacks use `struct hinic_hw_event_cb`; CEQ callbacks use `struct hinic_ceq_cb`.
- Debug APIs are `hinic_dump_ceq_info` and `hinic_dump_aeq_info`.

## Control Flow

- `init_eq` clears PI/CI registers, sets element size and page layout, programs control registers, arms CI, allocates pages, initializes work/tasklet state, configures MSI-X attributes, and requests an IRQ.
- AEQ interrupts clear MSI-X resend count and queue work; workqueue execution calls `aeq_irq_handler`, which walks descriptors until wrap mismatch and dispatches registered AEQ callbacks.
- CEQ interrupts clear MSI-X resend count and schedule a tasklet; tasklet execution calls `ceq_irq_handler`, which reads CEQ entries, extracts event type/data, and dispatches registered CEQ callbacks.
- Both handlers advance software consumer index, toggle wrap at queue end, and write CI with checksum plus interrupt armed state.
- `remove_eq` masks MSI-X, frees IRQ, cancels work or kills tasklet, clears queue length in hardware to stop DMA, updates CI unarmed, and frees pages.

## Dependencies

- Uses CSR register macros from `hinic_hw_csr.h` and register access/MSI-X helpers from `hinic_hw_if.h`.
- Uses management messaging for VF CEQ control register writes through `HINIC_COMM_CMD_CEQ_CTRL_REG_WR_BY_UP`.
- Uses Linux coherent DMA, workqueues, tasklets, IRQ APIs, and memory barriers.
- Consumed by management, mailbox, command queue, and device initialization paths.

## Integration Points

- `hinic_hw_dev.c` initializes AEQs early so management and mailbox events can be received.
- `hinic_hw_io.c` initializes CEQs before CMDQs and QPs so command and data completions can be delivered.
- `hinic_hw_mgmt.c` registers `HINIC_MSG_FROM_MGMT_CPU` AEQ callbacks.
- `hinic_hw_mbox.c` registers mailbox receive and send-result AEQ callbacks.
- `hinic_hw_cmdq.c` registers the `HINIC_CEQ_CMDQ` CEQ callback.

## Risks

- Callback registration state uses `cmpxchg` plus busy-wait unregister; handlers must clear running bits reliably.
- EQ page count is capped at `EQ_MAX_PAGES`; length/page-size changes can fail initialization.
- VF CEQ programming goes through management instead of direct CSR writes, adding firmware status failure modes.
- Wrap-bit logic is central to detecting whether hardware produced an entry; inverted semantics can drop or replay events.
- Removing EQs must clear hardware length before freeing DMA pages to avoid device DMA into freed memory.

## Test/Build Signals

- Build signal: AEQ/CEQ control bitfield macros from the header must match all register programming in this file.
- Initialization signal: IRQ request succeeds for each AEQ/CEQ and DMA pages are written into EQ MTT registers.
- Runtime signal: management, mailbox, and CMDQ callbacks receive events and CI updates rearm interrupts.
- Diagnostic signal: timeout paths can call `hinic_dump_aeq_info` or `hinic_dump_ceq_info` to show hardware/software indices and current entries.
