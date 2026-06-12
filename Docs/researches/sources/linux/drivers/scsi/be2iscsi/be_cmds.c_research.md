# Research: sources/linux/drivers/scsi/be2iscsi/be_cmds.c

## Purpose

`be_cmds.c` implements be2iscsi firmware command handling. It allocates and completes MCC work requests, sends bootstrap mailbox commands, creates/destroys hardware queues, posts iSCSI buffers, configures VLAN and firmware capabilities, processes asynchronous firmware events, initializes SLI communication, and detects adapter error states.

## Important APIs/Data Structures

- MCC lifecycle: `alloc_mcc_wrb()`, `free_mcc_wrb()`, `be_mcc_notify()`, `beiscsi_mccq_compl_wait()`, `beiscsi_process_mcc_compl()`, and `__beiscsi_mcc_compl_status()`.
- Bootstrap mailbox path: `wrb_from_mbox()`, `be_mbox_notify()`, and `beiscsi_process_mbox_compl()`.
- Queue creation/destruction: `beiscsi_cmd_eq_create()`, `beiscsi_cmd_cq_create()`, `beiscsi_cmd_mccq_create()`, `beiscsi_cmd_q_destroy()`, `be_cmd_create_default_pdu_queue()`, and `be_cmd_wrbq_create()`.
- iSCSI resource commands: `be_cmd_iscsi_post_template_hdr()`, `be_cmd_iscsi_remove_template_hdr()`, `be_cmd_iscsi_post_sgl_pages()`, and `beiscsi_cmd_iscsi_cleanup()`.
- Firmware/configuration commands: `beiscsi_check_supported_fw()`, `beiscsi_get_fw_config()`, `beiscsi_get_port_name()`, `beiscsi_set_host_data()`, `beiscsi_set_uer_feature()`, and `be_cmd_set_vlan()`.
- Error/event helpers: `beiscsi_process_async_event()`, `beiscsi_check_fw_rdy()`, `beiscsi_init_sliport()`, `beiscsi_detect_ue()`, and `beiscsi_detect_tpe()`.

## Control Flow

The driver uses two firmware-command paths. Early or serialized bootstrap commands use the mailbox memory protected by `mbox_lock`; the code prepares an embedded WRB, rings the mailbox doorbell in high/low DMA-address phases, polls for readiness, and checks the completion. Normal MCC commands allocate a queue WRB and tag under `mcc_lock`, fill the command, mark tag state running, ring the MCC doorbell, and later process completions from the MCC CQ.

Completion processing decodes tag and WRB index, handles late completions for timed-out commands by freeing saved DMA memory, calls callbacks for async MCC commands, ignores commands marked for status-only processing, or wakes the wait queue for synchronous callers. Asynchronous firmware events update link state, fail sessions on link down, trigger boot work, and report SLI optic misconfiguration events.

Queue creation commands build firmware contexts with AMAP bitfields, post DMA page lists, and record returned queue IDs. Firmware configuration reads ULP/CID/ICD resource counts, validates bounds, and records dual-ULP support. SLI initialization waits for firmware POST readiness, clears error bits, sends a function reset, then posts a special WRB to start communication.

## Dependencies

This file includes `iscsi_proto.h`, `be_main.h`, `be.h`, and `be_mgmt.h`. It depends on firmware ABI structures and opcodes from `be_cmds.h`, controller state from `be.h`, HBA state/logging/macros from `be_main.h`, and management helpers from `be_mgmt.h`. It uses PCI config access, DMA coherent allocation, MMIO doorbells, wait queues, spinlocks, mutexes, barriers, and SCSI/iSCSI session failure callbacks.

## Integration Points

`be_main.o` likely calls these routines during probe, queue setup, interrupt completion processing, error detection, and teardown. `be_iscsi.c` depends on MCC wait behavior for connection open/close and on link-event handling for session failure. Firmware is the central external integration: every command structure, opcode, queue ID, page list, and doorbell write must match adapter expectations.

## Risks

- MCC timeout handling intentionally defers WRB/tag/DMA cleanup until a late firmware completion; incorrect tag state can leak or double-free command memory.
- The source contains duplicated lines in visible paths, such as repeated timeout/error state updates, which may be harmless but should be treated as audit signals.
- Many commands branch on chip generation and dual-ULP awareness; mismatched firmware capability interpretation can create queues on the wrong ULP or with wrong context format.
- `be_cmd_iscsi_post_sgl_pages()` mutates `q_mem->dma` while posting pages, so callers must not expect it unchanged unless restored elsewhere.
- Hardware error detection relies on PCI config and SLI semaphore semantics that vary by generation.

## Test/Build Signals

Build signals include clean linkage with `be_main.o` and `be_mgmt.o`, correct struct layouts, and no endian conversion warnings. Runtime signals are successful firmware-ready polling, function reset, EQ/CQ/MCC/WRBQ/default-PDU queue creation, MCC completion wakeups, link-up/link-down async event handling, timeout recovery without leaks, and unload cleanup after queue destruction.
