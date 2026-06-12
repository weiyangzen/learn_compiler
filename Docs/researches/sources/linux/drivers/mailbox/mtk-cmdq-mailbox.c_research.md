# Research: sources/linux/drivers/mailbox/mtk-cmdq-mailbox.c

## Purpose
`mtk-cmdq-mailbox.c` implements the MediaTek GCE/CMDQ mailbox controller. Each mailbox channel represents a hardware command queue thread that executes DMA command packets and reports completion or failure back to the client.

## Important APIs/data structures
`struct cmdq` is the controller state: MMIO base, IRQ, IRQ mask, SoC platform data, thread array, clocks, and suspend flag. `struct cmdq_thread` stores per-thread base address, priority, active channel, and busy task list. `struct cmdq_task` wraps a client `cmdq_pkt`, DMA base, and list node. `struct gce_plat` describes thread count, address shift, infra offset, GCE clock count, VM support, and control bits. Exported helpers are `cmdq_get_mbox_priv()` and `cmdq_get_shift_pa()`.

## Control flow
Probe maps MMIO, obtains the IRQ and platform data, gets GCE clocks, prepares DMA mask, allocates channels and thread state, initializes GCE tokens and VM/control state, requests the shared IRQ, enables runtime PM, and registers the mailbox controller. `cmdq_xlate()` selects a thread by first mailbox cell and sets priority from the second cell. Sending allocates a `cmdq_task`. If the thread is idle it resets the thread, writes current/end addresses, priority, IRQ enable, and starts execution. If busy, it suspends the thread, either jumps directly to the new task or patches the previous packet's final instruction to jump to the new DMA address, updates end address, and resumes. IRQ handling scans active thread bits, clears thread IRQ status, locates the current task by hardware PC, completes tasks with callback data, handles errors, and disables idle threads. Shutdown aborts outstanding tasks; flush either aborts WFE tasks or waits for hardware disable.

## Dependencies
The driver depends on mailbox controller APIs, MediaTek CMDQ packet definitions, DMA sync/mapping semantics, runtime PM, clocks, OF matching, and `readl_poll_timeout_atomic()`.

## Integration points
Clients send `struct cmdq_pkt` through mailbox channels. Completion is delivered by `mbox_chan_received_data()` with `struct cmdq_cb_data`; the controller intentionally uses framework ACK mode rather than txdone IRQ/poll.

## Risks
Task chaining modifies client DMA command buffers, so cache synchronization and final instruction layout are critical. Error handling depends on mapping hardware PC back to task ranges. PM suspend warns but does not stop running tasks. `cmdq_mbox_flush()` has different behavior for WFE versus actively running threads.

## Test/build signals
Signals include SoC-compatible platform data builds, clock acquisition for one or multiple GCEs, successful command packet execution callbacks, IRQ error callbacks with `-ENOEXEC`, flush behavior, runtime suspend/resume clock toggling, and no task leaks after shutdown.
