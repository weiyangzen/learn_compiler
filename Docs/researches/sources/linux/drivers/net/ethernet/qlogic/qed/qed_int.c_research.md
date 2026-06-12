# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_int.c

## Purpose
`qed_int.c` implements QED slowpath interrupt, attention, status block, IGU CAM, CAU, and doorbell recovery support. It translates hardware AEU attention bits into callbacks and debug output, manages default and client status blocks, configures interrupt generation for INTA/MSI/MSI-X/poll modes, and provides status block debug and coalescing timer update helpers.

## Important APIs and Data Structures
- `struct qed_pi_info` maps slowpath producer indices to completion callbacks and cookies.
- `struct qed_sb_sp_info` owns the slowpath status block plus PI callback slots.
- `struct aeu_invert_reg_bit` and `struct aeu_invert_reg` describe AEU attention sources, parity flags, callbacks, and debug block ids.
- `struct qed_sb_attn_info` owns the attention status block, parity masks, known attention state, and MFW cleanup address.
- Public APIs include `qed_int_alloc/free/setup`, `qed_int_igu_enable`, `qed_int_igu_enable_int`, `qed_int_igu_disable_int`, `qed_int_sp_dpc`, `qed_int_sb_init/release/setup`, `qed_int_register_cb/unregister_cb`, `qed_int_igu_read_cam`, `qed_int_igu_reset_cam`, `qed_int_igu_init_pure_rt`, `qed_int_cau_conf_sb`, `qed_int_set_timer_res`, `qed_db_rec_handler`, and `qed_int_get_sb_dbg`.

## Control Flow
Allocation creates a coherent slowpath status block and attention status block, initializes parity masks from AEU descriptors, and stores them on the hwfn. Setup zeros status blocks, configures IGU attention message addresses, configures CAU entries for the slowpath SB, and initializes the slowpath tasklet.

On slowpath interrupt, `qed_int_sp_dpc` disables the SB, updates interrupt and attention indices, verifies that a DPC PTT exists, handles attention changes, invokes registered PI callbacks for protocol completions, acknowledges attention indices, and reenables the SB. Attention handling compares current bits and ack bits against `known_attn`, masks newly asserted bits in IGU, dispatches MCP events, and on deassertion scans AEU registers for parity and non-parity causes. Fatal callbacks trigger `qed_hw_err_notify`; benign causes are cleared and unmasked.

IGU CAM read captures current mapping memory into `qed_igu_info`; reset reassigns PF and VF status blocks according to MFW resource counts and SR-IOV VF counts. CAU setup writes status block address and variable entries either via runtime registers before init or DMAE after hardware init. Doorbell recovery handles DORQ overflow/drop attentions, flushes pending EDPM entries, clears sticky state, and replays saved doorbells.

## Dependencies
This file depends on QED hardware access, init runtime storage, MCP event handling, SPQ/slowpath IRQ APIs, SR-IOV/VF helpers, debug attention parsing, and generated register/HSI definitions. It uses coherent DMA for status blocks, tasklets for deferred processing, and direct BAR writes for IGU commands.

## Integration Points
The main device load path calls IGU CAM read/reset, interrupt allocation/setup, and interrupt enable. Protocols register slowpath completion callbacks with `qed_int_register_cb`. VF and SR-IOV paths consume IGU CAM entries and status block mappings. Doorbell recovery integrates with periodic recovery and DORQ attention state. Debug tooling calls `qed_int_get_sb_dbg`.

## Risks
Attention handling is tightly coupled to AEU descriptor bit lengths; descriptor mistakes can mask or misreport hardware faults. Fatal attentions disable future attention bits and can trigger recovery. Missing or leaked PTTs prevent DPC attention processing. Doorbell overflow recovery must flush DORQ carefully to avoid malformed EDPM continuation. IGU CAM reset must match MFW resource accounting and VF counts, or PF/VF status block ownership can be wrong. Coalescing timer writes use DMAE and require initialized hardware.

## Test and Build Signals
Build signals include successful resolution of AEU block ids, CAU/IGU registers, tasklet APIs, and debug attention APIs. Runtime signals include successful slowpath IRQ request, valid `igu_dsb_id`, correct PF/VF SB counts, no DPC "no p_sp_sb" or "Failed to allocate PTT" messages, successful protocol callback dispatch, and clean attention logs without fatal HW error notifications during normal operation.
