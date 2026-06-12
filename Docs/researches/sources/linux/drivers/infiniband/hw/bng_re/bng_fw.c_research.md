# Research: sources/linux/drivers/infiniband/hw/bng_re/bng_fw.c

## Purpose

This file implements the RoCE firmware communication channel for `bng_re`. It allocates command and completion queues, maps firmware mailbox/doorbell MMIO, starts CREQ interrupts, sends blocking command messages, processes firmware completions/events, initializes firmware, and deinitializes/stops the channel.

## Important APIs/Data Structures

- `bng_re_alloc_fw_channel()` allocates CREQ and CMDQ hardware queues and the `crsqe_tbl` cookie table.
- `bng_re_free_rcfw_channel()` frees the cookie table and queue memory.
- `bng_re_enable_fw_channel()` maps CMDQ/CREQ doorbells, starts IRQ handling, and writes initial queue configuration to firmware.
- `bng_re_disable_rcfw_channel()` stops IRQ/tasklet handling and unmaps MMIO.
- `bng_re_rcfw_start_irq()` and `bng_re_rcfw_stop_irq()` manage the CREQ interrupt vector, tasklet, IRQ name, and interrupt-enabled atomic state.
- `bng_re_rcfw_send_message()` is the main blocking command submission API.
- `bng_re_init_rcfw()` sends `CMDQ_BASE_OPCODE_INITIALIZE_FW`; `bng_re_deinit_rcfw()` sends `CMDQ_BASE_OPCODE_DEINITIALIZE_FW`.
- Key structures are `struct bng_re_rcfw`, `bng_re_cmdq_ctx`, `bng_re_creq_ctx`, `bng_re_crsqe`, `bng_re_cmdqmsg`, `bng_re_hwq`, and firmware HSI command/completion structures.

## Control Flow

Channel allocation first creates a queue-type CREQ with `BNG_FW_CREQE_MAX_CNT` entries, then a context-type CMDQ sized by `BNG_FW_CMDQE_MAX_CNT`, then allocates one command-response tracking entry per CMDQ element. Enable initializes command sequence state, maps the CMDQ mailbox from BAR 0, maps the CREQ consumer doorbell from BAR 2 plus the BNGE-provided offset, installs the MSI-X IRQ/tasklet, arms the CREQ doorbell, and writes `cmdq_init` into the firmware mailbox.

Command submission starts in `bng_re_rcfw_send_message()`, which extracts the opcode, validates firmware initialized/stall state, calls `__send_message()`, waits for the matching cookie completion, and maps firmware status into Linux errors. `__send_message()` checks queue slots under the HWQ lock, assigns a cookie, records response tracking state, programs optional side-buffer response DMA address/size, copies the request into 16-byte CMDQ entries, updates producer state, rings the CMDQ producer and trigger registers, and returns.

CREQ interrupts schedule `bng_re_service_creq()`. The tasklet polls valid completion entries up to a fixed budget, uses entry type to dispatch QP command completions or function events, updates statistics, advances the CREQ consumer with epoch handling, rearms the NQ/CREQ doorbell if entries were processed, and wakes command waiters. Command completion copies firmware response data before clearing in-use state and advancing CMDQ consumer accounting.

Firmware init prepares `cmdq_initialize_fw`, sets the doorbell page size, advertises supported hardware retransmit/optimized modify-QP features based on queried device attributes, passes the firmware stats context ID, sends the command, and marks `FIRMWARE_INITIALIZED_FLAG`. Deinit sends the matching deinitialize command and clears the flag.

## Dependencies

The file depends on PCI/MMIO APIs, IRQ/tasklet APIs, wait queues, spinlocks, memory barriers, local queue allocation from `bng_res.c`, firmware HSI definitions from `bng_roce_hsi.h`, TLV command helpers from `bng_fw.h`, and device attributes populated by the slow-path layer. Doorbell formats and completion entry fields come from firmware-generated headers.

## Integration Points

`bng_dev.c` calls allocation, enable, init, deinit, disable, and free functions during probe/remove. Slow-path code such as `bng_sp.o` uses `bng_re_rcfw_send_message()` to issue firmware commands. The resource layer provides HWQ allocation/free and doorbell ring helpers. BNGE-provided MSI-X vector and doorbell offset are consumed when enabling the channel.

## Risks

The command path is concurrency-sensitive: CMDQ producer/consumer, cookie reuse, response pointer lifetime, waiter liveness, and stall handling all rely on correct locking and memory barriers. `__wait_for_resp()` loops indefinitely until completion or a return path from service; timeout handling depends on wait behavior and firmware/IRQ progress. MMIO mapping has a suspicious check in `bng_re_map_creq_db()` that tests `reg.bar_id` instead of `reg.bar_base` before logging a missing resource. Cleanup must stop tasklets/IRQs before unmapping doorbells. Firmware state gates reject most commands before initialization, so init ordering with `QUERY_FUNC`/`QUERY_VERSION` is important.

## Test/Build Signals

Build signals include successful linkage to HSI command helpers, resource allocation, and tasklet/IRQ APIs. Runtime signals include CREQ IRQ registration success, command queue full ratelimited messages, firmware status logs, stall warnings, processed CREQ stats, successful firmware initialize/deinitialize, and clean probe/remove without IRQ, DMA, or MMIO leaks. Hardware firmware compatibility is required for real validation.
