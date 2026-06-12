# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_eqs.c

## Purpose
Implements asynchronous event queues (AEQs) and completion event queues (CEQs) for HINIC3. It allocates DMA-backed queue pages, programs queue control registers, requests interrupts, dispatches firmware/mailbox/CMDQ events, and tears queues down during device removal.

## Important APIs/Data Structures
Public APIs include `hinic3_aeqs_init()`, `hinic3_aeqs_free()`, `hinic3_ceqs_init()`, `hinic3_ceqs_free()`, callback register/unregister helpers, and dump helpers. Core state lives in `struct hinic3_eq`, `struct hinic3_aeqs`, and `struct hinic3_ceqs` from `hinic3_eqs.h`. Bitfield macros build AEQ/CEQ control words, parse EQ element descriptors, and write consumer indexes with arm state.

## Control Flow
Initialization allocates an AEQ or CEQ container, calls `init_eq()` for each queue, writes the indirect queue ID, resets hardware state, chooses page geometry, allocates DMA pages, writes physical page addresses, initializes wrapped bits, programs controls, arms the consumer index, requests IRQs, and enables MSI-X. AEQ interrupts clear resend timers and queue work; the work item drains up to `HINIC3_TASK_PROCESS_EQE_LIMIT` elements, dispatches callbacks, advances `cons_idx`, periodically updates hardware CI, and requeues if it hit the processing limit. CEQ interrupts are handled directly in a threaded IRQ and dispatch CEQ callbacks.

## Dependencies
This file depends on CSR definitions, queue page helpers from `hinic3_queue_common.h`, `hinic3_hwif` MMIO access, `hinic3_hw_comm` CEQ control mailbox command definitions, MSI-X helpers, Linux workqueues, IRQ APIs, DMA barriers, and endian conversion helpers.

## Integration Points
`hinic3_hwdev.c` allocates IRQs, initializes AEQs before mailbox registration, registers AEQ callbacks for mailbox and firmware messages, initializes CEQs before CMDQs, and registers `hinic3_cmdq_ceq_handler()` for `HINIC3_CMDQ`. `hinic3_mbox.c` and `hinic3_mgmt.c` receive AEQ-delivered payloads through these callbacks.

## Risks
The consumer-index/wrapped-bit protocol is sensitive to endian conversion and DMA barriers; stale reads can lose or duplicate events. AEQ callbacks run under `aeq_lock`, so callbacks must avoid sleeping lock inversions. Queue teardown disables work and writes zero control state, but must be ordered before freeing DMA pages to avoid hardware DMA into freed memory.

## Test/Build Signals
Useful validation includes interrupt storm tests, mailbox response timeout tests, command queue completion tests, and remove/unload tests while events are pending. Build checks should ensure callback prototypes match `hinic3_eqs.h` and the CEQ management command structures.
