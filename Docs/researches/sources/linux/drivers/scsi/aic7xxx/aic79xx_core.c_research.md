# Research: sources/linux/drivers/scsi/aic7xxx/aic79xx_core.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6595f8129ee6_0001: lines 1-9380
- chunk_d9a65b0b95e0_0002: lines 9381-10724

## Synthesized Findings

### chunk_6595f8129ee6_0001 lines 1-9380

# Chunk Research: chunk_6595f8129ee6_0001

Source path: `sources/linux/drivers/scsi/aic7xxx/aic79xx_core.c`
Line range: 1-9380

## Scope Summary

This chunk contains most of the AIC79xx shared SCSI HBA core: chip/static lookup tables, forward declarations, sequencer mode control, SCB/HSCB queueing, DMA-visible completion queue handling, interrupt dispatch, error recovery, transfer negotiation, message-loop handling, SCB allocation/free-list management, controller initialization/reset/config parsing, pause/suspend helpers, qinfifo/waiting-list search and abort logic, status/residual processing, target-mode event queuing, and the beginning of sequencer firmware loading. The range ends inside `ahd_loadseq()`, so sequencer patch evaluation, instruction download, stack probing, register dumping, SEEPROM/FlexPort access, and target-mode command processing continue in the next chunk.

## APIs And Entry Points

- Public/shared controller-mode APIs in this range include `ahd_set_modes()`, `ahd_save_modes()`, `ahd_restore_modes()`, `ahd_is_paused()`, `ahd_pause()`, and `ahd_unpause()`. They synchronize the driver's cached `src_mode`/`dst_mode` with hardware `MODE_PTR` and gate sequencer execution via `HCNTRL`.
- I/O and DMA helper APIs include `ahd_sg_setup()`, `ahd_sync_sglist()`, `ahd_fetch_transinfo()`, endian-sized register accessors `ahd_inw()/outw()/inl()/outl()/inq()/outq()`, SCB pointer accessors, SCB RAM readers, and `ahd_lookup_scb()`.
- Command/interrupt entry points include `ahd_queue_scb()`, `ahd_intr()`, `ahd_qinfifo_requeue_tail()`, `ahd_search_qinfifo()`, `ahd_reset_channel()`, `ahd_intr_enable()`, `ahd_pause_and_flushwork()`, `ahd_suspend()`, and `ahd_resume()`.
- Negotiation and device-info APIs include `ahd_find_syncrate()`, `ahd_update_neg_request()`, `ahd_set_syncrate()`, `ahd_set_width()`, `ahd_compile_devinfo()`, and `ahd_print_devinfo()`.
- Lifecycle/config APIs include `ahd_alloc()`, `ahd_softc_init()`, `ahd_set_unit()`, `ahd_set_name()`, `ahd_free()`, `ahd_reset()`, `ahd_init()`, `ahd_default_config()`, `ahd_parse_cfgdata()`, `ahd_parse_vpddata()`, and `ahd_controller_info()`.
- Target-mode APIs in `#ifdef AHD_TARGET_MODE` include target state allocation/free support, target message setup, target immediate-event queuing via `ahd_queue_lstate_event()`, and delivery via `ahd_send_lstate_events()`.
- Debug/diagnostic hooks include optional `ahd_dump_sglist()`, disabled `ahd_print_scb()`, optional `ahd_dumpseq()`, and many `AHD_DEBUG` guarded traces.

## Control Flow

- Initialization starts with `ahd_alloc()` allocating `ahd_softc`, seeprom storage, list/timer defaults, and platform resources. `ahd_softc_init()` sets pause/unpause defaults. Configuration then flows through `ahd_default_config()` or `ahd_parse_cfgdata()` to allocate the master target state, initialize per-target user/goal/current negotiation tables, and set controller flags. `ahd_init()` allocates shared DMA memory, sets up the qoutfifo/targetcmd/overrun/sentinel-HSCB layout, initializes SCB data, lets the platform customize, calls `ahd_chip_init()`, optionally performs termination current-sensing, restarts the sequencer, and starts the stats timer.
- `ahd_chip_init()` programs chip registers after reset: SCSI IDs, termination/parity/selection timing, interrupt masks, DFF/S/G state, PCI-X/LQI/LQO workarounds, sequencer vectors, SCB field offsets, negotiation tables, qout/qin/tqin queue positions, scratch RAM list heads, busy target table, command-size table, coalescing registers, and then invokes `ahd_loadseq()`.
- Normal command submission calls `ahd_queue_scb()`. It swaps the caller's HSCB into the pre-announced `next_queued_hscb`, records the tag in `scbindex`/`qinfifo`, populates data or no-transfer fields, applies common SCB fields, DMA-syncs the HSCB, and advances the host-new-SCB queue offset visible to the sequencer.
- `ahd_intr()` first uses DMA-visible completion queues as a fast path before reading `INTSTAT`. It handles `CMDCMPLT` by clearing the command interrupt, flushing posted writes or compensating for the interrupt-collision bug, running `ahd_run_qoutfifo()`, updating interrupt coalescing statistics, and optionally draining target command FIFO. It then dispatches fatal hardware errors, PCI/split interrupts, sequencer interrupts, and SCSI interrupts.
- Completion processing uses `ahd_check_cmdcmpltqueues()`, `ahd_run_qoutfifo()`, and `ahd_complete_scb()`. Completion entries either call `ahd_done()` directly or route status/residual cases to `ahd_handle_scb_status()`. `ahd_flush_qoutfifo()` is a heavier drain path used during pause/reset; it flushes good-status FIFO entries, data FIFOs, completion DMA lists, queue-freeze completions, and on-chip completion lists.
- Sequencer interrupts are decoded in `ahd_handle_seqint()`. Cases cover nonpacketized entry, illegal phases, packetized status overrun, sense DMA setup, command-phase recovery for packetized devices, host message loops, no-match reselection, protocol violation, ignored wide residue, missed busfree, data overrun, message-generation failures, task-management completion, tracepoints, and hardware-error forwarding.
- SCSI interrupts are decoded in `ahd_handle_scsiint()`. The handler normalizes status against enabled masks, finds the active SCB if identified, handles transceiver changes, offset overruns, external bus resets, SCSI parity/CRC transmission errors, LQO/LQI status, selection timeouts, selection state changes, SCSI cell parity, packetized/nonpacketized busfree, and an explicit missing-case diagnostic path.
- Error recovery generally pauses or confirms a safe sequencer location, drains pending completions before destructive reset/abort work, clears chip interrupt state, updates software queues/SCB statuses, resets negotiation to async/narrow when the target or bus identity is suspect, and restarts or unpauses the sequencer.

## State And Data Structures

- `struct ahd_softc` is the central mutable state holder. This chunk touches mode shadows, pause/unpause register templates, feature/bug/flag masks, pending SCB lists, free SCB lists, tag index, qinfifo/qoutfifo/tqinfifo positions, DMA tags/maps, shared memory layout, message buffers/state, negotiation target states, interrupt coalescing counters, bus reset state, current sensing, iocell options, critical-section tables, and target-mode event buffers.
- Static tables map chip IDs to names, hard-error bits to messages, and SCSI bus phases to default host messages and diagnostics. The sequencer binary and patch/critical-section metadata are imported from `aic79xx_seq.h`.
- SCB state is split between host `struct scb`, DMA-visible `struct hardware_scb`, in-core `scbindex[]`, on-chip SCB RAM, qinfifo history, waiting-TID lists, busy-target tables, qoutfifo completions, and optional target-mode FIFOs. Helpers consistently save/restore `SCBPTR` and modes around on-chip list/table manipulations.
- Transfer negotiation state is kept per enabled target in `ahd_tmode_tstate` and per initiator/target pair in `ahd_initiator_tinfo` with `user`, `goal`, and `curr` transfer info. The chip negotiation table is separately programmed by `ahd_update_neg_table()`.
- Message state uses `msg_type`, `msg_flags`, `msgout_buf`, `msgout_len`, `msgout_index`, `msgin_buf`, `msgin_index`, and `send_msg_perror`. Message-loop functions mutate these fields while coordinating SCSI ATN/REQ/ACK behavior through chip registers.
- Initialization progress is tracked by `ahd->init_level` and `scb_data->init_level`, allowing `ahd_free()` and `ahd_fini_scbdata()` to unwind partial setup with switch/fallthrough cleanup.

## Dependencies

- Local headers `aic79xx_osm.h` and `aic79xx_inline.h` provide OS mapping, platform callbacks, lock/timer helpers, queue macros, endian conversion, DMA interfaces, CAM/SCSI status constants, `struct ahd_softc`, `struct scb`, and many register/bit definitions.
- `aicasm/aicasm_insformat.h` and generated `aic79xx_seq.h` provide sequencer instruction layout, `seqprog`, `patches`, `critical_sections`, labels, and constants consumed by `ahd_chip_init()` and `ahd_loadseq()`.
- OS/platform callbacks used heavily here include `ahd_platform_alloc/free/init`, `ahd_platform_set_tags`, `ahd_platform_scb_free`, `ahd_platform_freeze_devq`, `ahd_platform_abort_scbs`, `ahd_send_async`, `ahd_done`, `ahd_print_path`, `ahd_lock/unlock`, timer APIs, `xpt_*` target-mode APIs, and PCI config helpers.
- DMA dependencies include tag creation/destruction, DMA-safe memory allocation/free, map load/unload/sync, and bus address callbacks. The driver assumes coherent use of `BUS_DMASYNC_*` around SCB, SG, sense, and shared completion/target command buffers.
- SCSI protocol helpers include SPI message builders (`spi_populate_sync_msg`, `spi_populate_width_msg`, `spi_populate_ppr_msg`), SCSI sense/status structures, CAM status values, SCSI phase constants, and task-management/message constants.

## Risks And Edge Cases

- Hardware mode correctness is critical. Many helpers assert specific modes only under debug builds; production relies on explicit save/set/restore discipline. A missing restore or register access in the wrong mode can corrupt unrelated chip state.
- Several loops busy-wait on hardware bits without scheduler yielding, including pause acknowledgement, DMA disable, chip reset acknowledgement, FIFO free, selection completion, and critical-section stepping. Hardware lockup paths are partly bounded, but some short wait loops are unbounded.
- Queue/list manipulation is fragile because SCBs exist simultaneously in host lists, qinfifo history, on-chip waiting lists, busy-target tables, pending lists, and completion queues. `ahd_search_qinfifo()` rebuilds queues while optionally completing/removing entries; mistakes can duplicate or lose SCBs.
- Residual and ignore-wide-residue code walks SG lists backward from hardware residual pointers and must match 32-bit versus 64-bit SG formats. Corrupt or stale residual pointers can underflow to the entry before the SG list; only some invalid cases panic.
- Error handlers often call `panic()` for internal inconsistency, invalid SCB references, critical-section loops, and unexpected task-management functions. This is suitable for old low-level driver assumptions but is a high-impact failure mode.
- Negotiation state changes are split across `user`, `goal`, `curr`, target auto-negotiate masks, SCB `MK_MESSAGE`, chip negotiation tables, and pending SCBs. Ordering bugs can cause stale transfer settings or repeated/omitted negotiation.
- Packetized recovery is highly dependent on chip bug flags such as `AHD_INTCOLLISION_BUG`, `AHD_CLRLQO_AUTOCLR_BUG`, `AHD_NLQICRC_DELAYED_BUG`, `AHD_PKTIZED_STATUS_BUG`, `AHD_PACED_NEGTABLE_BUG`, `AHD_BUSFREEREV_BUG`, and `AHD_SCSIRST_BUG`. Behavior changes substantially by silicon revision.
- `ahd_handle_msg_reject()` assumes a valid `scb` before checking tagged-command rejection in one branch; earlier branches tolerate `scb == NULL`. Callers usually run during an active connection, but malformed message flow could expose this.
- `ahd_handle_hwerrint()` calls `panic("BRKADRINT")` before the later abort/free cleanup code, making that cleanup unreachable after the panic path.
- `ahd_pause_and_flushwork()` decrements `qfreeze_cnt` before looping and later increments it; if `qfreeze_cnt` is unsigned, the temporary decrement intentionally maps to the kernel queue-freeze convention but is easy to misread and risky if invariants change.
- `ahd_update_coalescing_values()` writes negative command thresholds into byte registers. This depends on hardware two's-complement threshold semantics and on `maxcmds`/`mincmds` being clamped before negation.
- The chunk ends while `ahd_loadseq()` is constructing critical-section tables and downloading patched sequencer instructions. Risks around patch skipping, `downloaded` address accounting, and final `ahd->critical_sections` setup are only partially visible here.

## Unresolved Cross-Chunk References

- `ahd_loadseq()` starts at line 9255 and is incomplete at line 9380. The next chunk must cover the rest of the sequencer download loop, critical-section table finalization, instruction emission, and any mode/register cleanup after loading.
- Function declarations at the top include implementations outside this chunk: `ahd_check_patch()`, `ahd_resolve_seqaddr()`, `ahd_download_instr()`, `ahd_probe_stack_size()`, `ahd_print_register()`, `ahd_dump_card_state()`, `ahd_dump_scbs()`, SEEPROM/VPD checksum helpers, FlexPort read/write helpers, and target-mode command handling.
- `ahd_chip_init()` calls `ahd_resolve_seqaddr()` and `ahd_loadseq()` whose patch-label resolution and instruction write behavior are unresolved until later lines.
- `ahd_init()` calls `ahd_probe_stack_size()` before allocating `saved_stack`; the probing algorithm and assumptions about sequencer stack size are outside this chunk.
- Diagnostics in this chunk call `ahd_dump_card_state()` and `ahd_dump_scbs()` frequently, but the exact register/SCB dump coverage is in the next chunk.
- EEPROM/VPD parse code calls `ahd_verify_vpd_cksum()` here and likely pairs with SEEPROM checksum/read/write helpers beyond line 9380.
- Target-mode event setup is visible, but `ahd_update_scsiid()`, `ahd_run_tqinfifo()`, and `ahd_handle_target_cmd()` are declared and used conditionally with implementations beyond this chunk.

## Research Notes

- Lines 1-263 establish the file as an OS-shareable core and define the lookup tables, generated sequencer include, and the high-level API surface via prototypes.
- Lines 274-1179 implement mode management, scatter/gather setup, DMA sync helpers, register accessors, SCB pointer helpers, SCB queueing, command completion queue probes, interrupt dispatch, and sequencer restart/FIFO clear primitives.
- Lines 1182-3564 cover qoutfifo draining, packetized data FIFO emulation, completion processing, hardware/sequencer/SCSI interrupt handlers, transmission/LQI/busfree/protocol recovery, critical-section stepping, and interrupt-status clearing.
- Lines 3595-5974 implement target transfer state allocation, sync/width/PPR negotiation policy, negotiation table programming, pending-SCB negotiation updates, device-info derivation, initiator/target message-loop setup, message construction/parsing, message reject handling, ignore-wide-residue correction, data-pointer reinitialization, device-reset handling, and SG allocation sizing.
- Lines 6035-7539 implement controller allocation/free, reset, SCB probing, DMA tag/map allocation for SCB/HSCB/SG/sense resources, SCB free-list/collision management, controller info formatting, timer helper, main controller initialization, and chip register initialization.
- Lines 7540-9380 implement default and EEPROM/VPD config parsing, interrupt enable/coalescing controls, pause/flush/suspend/resume helpers, busy-target table access, qinfifo and waiting-list search/removal, SCB abort and bus reset recovery, stats timer update, SCSI status/autosense/residual processing, target-mode event delivery, optional sequencer dump, and the first half of sequencer program loading.


### chunk_d9a65b0b95e0_0002 lines 9381-10724

# Chunk Research: chunk_d9a65b0b95e0_0002

Source path: `sources/linux/drivers/scsi/aic7xxx/aic79xx_core.c`
Line range: 9381-10724

## Scope

This chunk is the end of sequencer download support plus a diagnostic/configuration block for the Adaptec AIC79xx SCSI driver. It begins inside the final loop of `ahd_loadseq()`, then defines helpers for patch-aware sequencer address resolution and instruction download, sequencer stack probing, register/card-state dumping, SEEPROM and flexport access, and target-mode queue handling guarded by `AHD_TARGET_MODE`.

Several routines in this range are public driver helpers declared in `aic79xx.h`, while others are file-local support routines declared near the top of `aic79xx_core.c`. The final target-mode LUN enable/disable implementation is present but enclosed in `#if NOT_YET`, so it documents intended behavior but is not compiled in this tree.

## APIs And Data Defined

- `ahd_check_patch(struct ahd_softc *ahd, const struct patch **start_patch, u_int start_instr, u_int *skip_addr)` is a static sequencer-loader helper. It walks the generated `patches[]` table, calls each patch predicate, advances the caller's patch cursor, and reports whether the instruction at `start_instr` should be downloaded.
- `ahd_resolve_seqaddr(struct ahd_softc *ahd, u_int address)` is a static address translator for sequencer branch/call targets. It replays patch skipping from instruction 0 to `address` and subtracts skipped instructions so branch targets point at the compacted downloaded image.
- `ahd_download_instr(struct ahd_softc *ahd, u_int instrptr, uint8_t *dconsts)` decodes one generated sequencer instruction from `seqprog`, applies patch-aware branch target resolution, substitutes download constants when the parity bit marks an immediate operand, recomputes odd parity, endian-converts for the sequencer, and writes four bytes to `SEQRAM`.
- `ahd_probe_stack_size(struct ahd_softc *ahd)` writes increasing nonzero patterns through the sequencer `STACK` register and reads them back to infer the usable call stack depth.
- `ahd_print_register(...)` is an exported diagnostic formatting helper used by generated register-print wrappers. It prints a raw register value and decodes bit names from an `ahd_reg_parse_entry_t` table when one is provided.
- `ahd_dump_card_state(struct ahd_softc *ahd)` is an exported diagnostic dump routine used by error paths and OS glue. It pauses the controller when needed, saves/restores mode state, prints mode-independent registers, pending/free SCB lists, completion queues, DFF FIFO state, LQIN bytes, config/CCHAN registers, current SCB fields, CDB bytes, and the sequencer stack.
- `ahd_read_seeprom(...)`, `ahd_write_seeprom(...)`, `ahd_verify_cksum(...)`, `ahd_acquire_seeprom(...)`, and `ahd_release_seeprom(...)` are exported SEEPROM helpers. The read/write routines use controller SEEPROM state-machine registers; `ahd_verify_cksum()` validates `struct seeprom_config`; acquire currently always succeeds and release is a no-op.
- `ahd_wait_seeprom(struct ahd_softc *ahd)` and `ahd_verify_vpd_cksum(struct vpd_config *vpd)` are static support routines. The VPD checksum helper is consumed by `ahd_parse_vpddata()` outside this range.
- `ahd_write_flexport(struct ahd_softc *ahd, u_int addr, u_int value)` and `ahd_read_flexport(struct ahd_softc *ahd, u_int addr, uint8_t *value)` are exported board flexport register accessors. They validate addresses 0-7, arbitrate via `BRDCTL`, and use `BRDDAT`/`BRDSTB`/`BRDRW`.
- Under `AHD_TARGET_MODE`, `ahd_find_tmode_devs(...)` validates and resolves target-mode `tstate`/`lstate` for a CAM CCB, `ahd_handle_en_lun(...)` contains an uncompiled LUN enable/disable implementation, `ahd_update_scsiid(...)` contains uncompiled multi-TID SCSI ID maintenance, `ahd_run_tqinfifo(...)` drains target-command DMA entries, and `ahd_handle_target_cmd(...)` packages one firmware-reported target command into an accept-TIO CCB.

## Control Flow

The sequencer-loader tail continues the loop from the previous chunk. For each generated instruction, it skips disabled patch regions, maps generated critical-section begin/end points into downloaded instruction addresses, calls `ahd_download_instr()`, and increments `downloaded`. After the loop it stores `ahd->num_critical_sections`, copies the compacted critical-section table with `kmemdup(..., GFP_ATOMIC)` if nonempty, disables sequencer RAM load mode by writing `SEQCTL0`, and optionally logs firmware/download configuration when `bootverbose` is set.

Patch control flow is cursor-based. `ahd_check_patch()` assumes the caller passes a monotonically advancing `start_patch`; when a patch predicate returns false, `skip_addr` is set to `start_instr + skip_instr` and the patch cursor jumps by `skip_patch`. If `start_instr` remains below `skip_addr`, the instruction is rejected. `ahd_resolve_seqaddr()` uses the same helper in a replay loop, accumulating the number of skipped instructions before a branch target.

Instruction download has a compact dispatch by sequencer opcode. Branch and call opcodes first resolve `format3.address`, then fall through into the ALU/move handling. ALU/move opcodes use a nonzero generated parity bit as a marker that `immediate` indexes the `dconsts` table, clear parity, then fall through to parity generation. `AIC_OP_ROL` only gets parity generation and output. Unknown opcodes panic.

`ahd_dump_card_state()` has defensive diagnostic flow: pause if necessary, save modes, force SCSI mode for global registers, print queues and SCB state with bounded `AHD_SCB_MAX` loops, inspect each DFF mode, then restore the previous modes and unpause only if this routine paused the card. It also saves the sequencer stack into `ahd->saved_stack[]`, prints it, and pushes entries back in reverse order to preserve hardware stack contents.

SEEPROM reads loop from `start_addr` to `start_addr + count`, program `SEEADR`/`SEECTL`, wait for completion, then read either as a raw byte stream or as host-endian 16-bit words. SEEPROM writes first enable writes, loop through words, and then always issue write-disable before returning the per-write status unless write-disable itself times out. Both routines return `EINVAL` if `count` is zero because their data loops never run.

Flexport access is synchronous and small-address-space. Both read and write assert SCSI mode, panic for `addr > 7`, request board arbitration with `BRDEN`, wait up to roughly two seconds for `FLXARBACK`, and clear `BRDCTL` after the transaction.

Target-mode queue flow is interrupt/reset oriented. `ahd_run_tqinfifo()` syncs the target-command DMA area for CPU reads, repeatedly processes valid `targetcmds[tqinfifonext]`, stops if no accept-TIO resource is available, clears `cmd_valid` after successful processing, resyncs that descriptor for device writes, advances `tqinfifonext`, and lazily mirrors queue position bits into `HS_MAILBOX`. `ahd_handle_target_cmd()` resolves initiator/target/lun, falls back to `ahd->black_hole` for disabled LUNs, removes an accept-TIO from `lstate->accept_tios`, fills tag/CDB/status fields, freezes non-disconnect commands, and completes the CCB with `xpt_done()`.

## State And Data Effects

- Sequencer loading mutates `ahd->num_critical_sections`, `ahd->critical_sections`, sequencer RAM through `SEQRAM`, `SEQCTL0`, and the program counter state inherited from the previous chunk.
- Patch and address resolution depend on generated firmware data: `patches[]`, patch predicate callbacks, `seqprog`, `critical_sections[]`, `download_consts`, and opcode/format unions.
- Diagnostic dumping reads many MMIO and SCB SRAM registers, temporarily changes controller mode, pauses/unpauses the sequencer, changes `SCBPTR` while traversing lists, and preserves/restores the hardware stack and saved mode state.
- SEEPROM and flexport routines directly program controller I/O registers (`SEEADR`, `SEECTL`, `SEEDAT`, `SEESTAT`, `BRDCTL`, `BRDDAT`) and rely on polling loops with microsecond delays.
- `ahd_verify_vpd_cksum()` and `ahd_verify_cksum()` are pure checksum validators over `struct vpd_config` and `struct seeprom_config`; they return 1 for valid, 0 for invalid.
- Target-mode helpers mutate `ahd->flags` (`AHD_TQINFIFO_BLOCKED`), `ahd->tqinfifonext`, target command `cmd_valid`, per-LUN accept-TIO queues, CCB fields, and `ahd->pending_device` for immediate commands. The uncompiled LUN-enable block would also mutate `enabled_targets`, `enabled_luns`, `black_hole`, `TARGID`, `SCSISEQ_TEMPLATE`, `SCSISEQ1`, and initiator/target role flags.

## Dependencies

- Hardware access wrappers and mode helpers from earlier in this file and headers: `ahd_inb/outb/inw/outw/inl/outsb`, `ahd_set_modes`, `ahd_save_modes`, `ahd_restore_modes`, `ahd_pause`, `ahd_unpause`, `ahd_is_paused`, `ahd_flush_device_writes`, `ahd_delay`, and `AHD_ASSERT_MODES`.
- Generated sequencer firmware/register artifacts: `seqprog`, `patches`, `critical_sections`, `NUM_CRITICAL_SECTIONS`, `union ins_formats`, opcode constants, `ahd_reg_parse_entry_t`, and generated `ahd_*_print()` register decoders from `aic79xx_reg.h_shipped`/`aic79xx_reg_print.c_shipped`.
- Core driver state structures from `aic79xx.h`: `struct ahd_softc`, `struct scb`, `struct seeprom_config`, `struct vpd_config`, `struct target_cmd`, `struct ahd_tmode_tstate`, and `struct ahd_tmode_lstate`.
- Kernel and driver utility APIs/macros: `printk`, `panic`, `kmemdup`, `GFP_ATOMIC`, `offsetof`, `memcpy`, `min`, `fallthrough`, `ARRAY_SIZE`, queue macros (`LIST_FOREACH`, `TAILQ_FOREACH`, `SLIST_*`), DMA sync helpers, and endian helpers.
- CAM/SCSI target-mode interfaces under `AHD_TARGET_MODE`: `union ccb`, `struct ccb_accept_tio`, CAM status constants, `xpt_done`, `xpt_create_path`, `xpt_free_path`, `xpt_path_*`, `xpt_print_path`, `ahd_freeze_ccb`, `SIM_CHANNEL`, `SIM_SCSI_ID`, and message/CDB constants.
- External consumers include `ahd_init()`/chip initialization for `ahd_loadseq()` and `ahd_probe_stack_size()`, error and interrupt paths for `ahd_dump_card_state()`, PCI/termination setup for flexport helpers, configuration parsing for checksum helpers, and reset/interrupt handling for `ahd_run_tqinfifo()`.

## Risks And Invariants

- Patch compaction must be consistent between download-time instruction skipping and branch-target resolution. If a patch predicate has side effects or if patch cursors are not traversed in generated order, sequencer branch/call addresses can point into the wrong downloaded instruction.
- `ahd_download_instr()` overloads the generated parity bit as an immediate-substitution marker before recomputing hardware parity. Any change to sequencer assembler output or parity convention must preserve that contract.
- The odd-parity loop covers bits 0-30 and then writes bit 31 via `format1.parity`. Opcode format definitions must keep parity at the expected bit position.
- `ahd_probe_stack_size()` intentionally writes until verification fails. It assumes stack wrap/backfill behavior is benign and that nonzero patterns distinguish real entries from zero-fill behavior.
- `ahd_print_register()` dereferences `cur_column` even when `table == NULL`; callers in generated wrappers pass a valid pointer, but the exported function is not robust to `table == NULL && cur_column == NULL`.
- `ahd_dump_card_state()` is diagnostic but not passive: it pauses the device, changes modes, changes `SCBPTR`, and reads/pushes the sequencer stack. It carefully restores state, but calling it in unstable hardware conditions can still perturb timing.
- SEEPROM and flexport polling loops have fixed iteration counts and can return `ETIMEDOUT`. Callers must handle configuration data being unavailable rather than assuming hardware always responds.
- SEEPROM address/count arithmetic is unchecked for overflow or device size; callers are expected to pass validated ranges.
- Flexport helpers panic on invalid address rather than returning `EINVAL`, so user-controlled or unchecked flexport addresses would be unsafe.
- `ahd_handle_target_cmd()` assumes a non-NULL `lstate` after optional black-hole fallback. If target mode is active without a black-hole or enabled LUN for the command, this path can dereference NULL. The surrounding target-mode enablement contract is therefore critical.
- Much of target-mode LUN lifecycle code is inside `#if NOT_YET`; enabling it later would need review for locking, resource lifetime, and role-transition behavior against the rest of the modern Linux driver.

## Unresolved Cross-Chunk References

- The start of `ahd_loadseq()` is in the previous chunk. That earlier range defines and fills `download_consts`, initializes `cs_table`, `begin_set`, `end_set`, `cur_patch`, `cur_cs`, `downloaded`, and `skip_addr`, and puts the sequencer into `LOADRAM` mode before this chunk's loop tail.
- Generated firmware arrays and patch predicate functions are outside this range, so the exact feature/bug flags that include or exclude sequencer code cannot be validated from this chunk alone.
- `ahd_dumpseq()` and the optional `AHD_DUMP_SEQ` support precede this range; only the downstream download helpers are visible here.
- Callers of `ahd_read_seeprom()`, `ahd_write_seeprom()`, `ahd_verify_cksum()`, and `ahd_acquire_seeprom()` are outside this chunk, so SEEPROM range validation and fallback policy must be checked in initialization/probe code.
- `ahd_parse_vpddata()` outside this chunk uses `ahd_verify_vpd_cksum()`, but this range alone does not show how VPD was read or byte-swapped before validation.
- Target-mode event queuing and notification helpers are defined before this chunk, while the target-mode queue is invoked from interrupt and reset paths outside this range. Full target-mode correctness depends on those callers and on whether `AHD_TARGET_MODE` is enabled in the build.
- The file ends at line 10724 with `#endif` for `AHD_TARGET_MODE`; there is no later code in this source file for additional cleanup or postamble behavior.

