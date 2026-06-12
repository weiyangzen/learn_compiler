# Research: sources/linux/drivers/ufs/core/ufshcd.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_14faa813f5a7_0001: lines 1-9438
- chunk_6ef2f447ebed_0002: lines 9439-11498

## Synthesized Findings

### chunk_14faa813f5a7_0001 lines 1-9438

# Chunk Research: chunk_14faa813f5a7_0001

Source path: `sources/linux/drivers/ufs/core/ufshcd.c`
Line range: 1-9438

## Scope And Role

This chunk covers the first 9438 lines of the Linux UFS host controller core driver. It includes module parameters, controller register helpers, UIC command handling, clock gating and scaling, SCSI command submission and completion, device-management queries, descriptor parsing, link startup, power-mode negotiation, interrupt handling, error recovery, task-management functions, well-known LU discovery, device-feature probing, MCQ setup, and the main `ufshcd_device_init()` / `ufshcd_probe_hba()` path.

The chunk ends immediately after `ufshcd_probe_hba()`. The next chunk starts with `ufshcd_async_scan()` and continues into the SCSI host template, regulator/clock initialization, power-management callbacks, allocation/init/remove, and module registration. Those later definitions are visible as prototypes or callees here but are not fully researched in this chunk.

## Public And Exported APIs In This Chunk

- `ufshcd_dump_regs()` dumps aligned MMIO register ranges through a temporary atomic allocation and `ufshcd_hex_dump()`. It skips selected UIC error registers when dumping from offset 0.
- IRQ controls: `ufshcd_enable_irq()` and `ufshcd_disable_irq()` toggle Linux IRQ enable state using `hba->is_irq_enabled`.
- PM QoS: `ufshcd_pm_qos_init()`, `ufshcd_pm_qos_exit()`, and `ufshcd_pm_qos_update()` manage CPU latency QoS votes under `hba->pm_qos_mutex`.
- Clock/OPP: `ufshcd_opp_config_clks()` and `ufshcd_scale_clks()` expose clock-rate changes and vendor notifications.
- Command-processing pause/resume: `ufshcd_pause_command_processing()` and `ufshcd_resume_command_processing()` quiesce/unquiesce SCSI tags and hold `clk_scaling_lock`.
- Clock gating: `ufshcd_hold()`, `ufshcd_release()`, and `ufshcd_clkgate_delay_set()` manage the runtime clock-gating state machine.
- Device/query APIs: `ufshcd_copy_query_response()`, `ufshcd_query_flag()`, `ufshcd_query_attr()`, `ufshcd_query_attr_retry()`, `ufshcd_query_descriptor_retry()`, `ufshcd_read_desc_param()`, and `ufshcd_read_string_desc()` send UFS query UPIUs and parse descriptors.
- UIC/DME APIs: `ufshcd_send_uic_cmd()`, `ufshcd_dme_reset()`, `ufshcd_dme_configure_adapt()`, `ufshcd_dme_enable()`, `ufshcd_dme_set_attr()`, `ufshcd_dme_get_attr()`, `ufshcd_dme_rmw()`, `ufshcd_uic_tx_eqtr()`, `ufshcd_send_bsg_uic_cmd()`, `ufshcd_uic_change_pwr_mode()`, `ufshcd_change_power_mode()`, and `ufshcd_config_pwr_mode()` provide UniPro and power-mode control.
- Recovery/control: `ufshcd_link_recovery()` and `ufshcd_force_error_recovery()` expose recovery entry points.
- Hibern8/autohibern8: `ufshcd_uic_hibern8_enter()`, `ufshcd_uic_hibern8_exit()`, and `ufshcd_auto_hibern8_update()` control link low-power state.
- HBA state: `ufshcd_is_hba_active()`, `ufshcd_make_hba_operational()`, `ufshcd_hba_stop()`, and `ufshcd_hba_enable()` manipulate controller enable and request-list run-stop state.
- Event/exception helpers: `ufshcd_update_evt_hist()`, `__ufshcd_write_ee_control()`, `ufshcd_write_ee_control()`, `ufshcd_update_ee_control()`, and `ufshcd_read_device_lvl_exception_id()` maintain exception-event masks and counters.
- WriteBooster: `ufshcd_wb_toggle()`, `ufshcd_wb_toggle_buf_flush()`, and `ufshcd_wb_set_resize_en()` configure WB flags and attributes.
- Raw management paths: `ufshcd_exec_raw_upiu_cmd()` and `ufshcd_advanced_rpmb_req_handler()` expose raw NOP/query/TMF and advanced RPMB request handling.
- Error-handler hooks: `ufshcd_try_to_abort_task()` is exported internally for abort logic, and SCSI EH callbacks such as `ufshcd_abort()`, `ufshcd_eh_device_reset_handler()`, and `ufshcd_eh_host_reset_handler()` are defined here but wired to the SCSI template after this chunk.
- Device identification/quirks: `ufshcd_fixup_dev_quirks()` and `ufshcd_parse_dev_ref_clk_freq()` are available to variant/platform code.

## Major Internal Data And State

- `struct ufs_hba` is the central mutable state. This chunk updates `ufshcd_state`, `eh_flags`, `errors`, `uic_error`, `saved_err`, `saved_uic_err`, `force_reset`, `outstanding_reqs`, `outstanding_tasks`, `active_uic_cmd`, `uic_async_done`, `curr_dev_pwr_mode`, `uic_link_state`, `pwr_info`, `max_pwr_info`, `dev_info`, `ufs_stats`, `clk_gating`, `clk_scaling`, `ee_ctrl_mask`, `ee_drv_mask`, `ee_usr_mask`, `auto_bkops_enabled`, and MCQ queue fields.
- Power-management level mapping is stored in `ufs_pm_lvl_states[]`, mapping `UFS_PM_LVL_*` values to device power mode and UIC link state. Inline helpers convert between pm level and device/link modes.
- `ufs_fixups[]` is the built-in device-quirk table keyed by manufacturer/model. It adds known workarounds such as delay before low power mode, PA_TACTIVATE handling, PA_HIBERN8TIME override, DL NAC recovery, and timestamp suppression.
- DMA-visible memory includes the UTP transfer request descriptor list (`utrdl_base_addr`), command descriptor list (`ucdl_base_addr`), task-management descriptor list (`utmrdl_base_addr`), and per-command local reference block pointers derived by `ufshcd_init_lrb()`.
- Clock gating uses `CLKS_ON`, `REQ_CLKS_OFF`, `CLKS_OFF`, and `REQ_CLKS_ON` states plus `active_reqs`, `is_suspended`, delayed `gate_work`, and `ungate_work`.
- Clock scaling tracks devfreq state, target frequency, active request count, busy windows, saved power mode, minimum gear, WB gear threshold, and sysfs enable state.
- Error handling uses sticky `saved_err` and `saved_uic_err` bits. `ufshcd_schedule_eh_work()` chooses fatal versus nonfatal EH state based on force reset, broken link, and fatal UIC/error masks.
- Query/device management uses a single reserved internal command protected by `hba->dev_cmd.lock`, with query request/response storage in `hba->dev_cmd.query`.

## Initialization And Probe Flow

1. Early module parameters configure MCQ default use, UIC command timeout, and device command timeout. `is_mcq_supported()` requires both hardware support and `use_mcq_mode`.
2. `ufshcd_hba_capabilities()` reads UFSHCI capabilities, request/task slots, RTT count, crypto capabilities, MCQ/LSDB support, and MCQ capabilities.
3. `ufshcd_memory_alloc()` allocates coherent DMA memory for UCDL, UTRDL, and UTMRDL with UFSHCI-required alignment. `ufshcd_host_memory_configure()` fills command descriptor base addresses and response/PRDT offsets.
4. `ufshcd_hba_enable()` either executes the normal HCE sequence (`ufshcd_hba_execute_hce()`) or the broken-HCE workaround using DME reset/enable. It enables UIC interrupts and calls variant pre/post notifications.
5. `ufshcd_device_init()` sets reset state, performs link startup, clears debug counters, marks link active, optionally reconfigures MCQ after reset, verifies NOP OUT/NOP IN, sets and polls `fDeviceInit`, optionally reads device descriptors/parameters, and finishes with `ufshcd_post_device_init()`.
6. `ufshcd_device_params_init()` reads geometry and device descriptors, applies quirks, probes WriteBooster/temp/device-level exception support, configures RTT and ref-clock wait, checks power-on write protection, and populates max power mode.
7. `ufshcd_post_device_init()` applies UniPro quirks, marks the UFS device active, resets DME QoS notification, resets Auto BKOPS state, sets timestamp if supported, programs device ref clock in low-speed mode, and gears up to max power mode if known.
8. `ufshcd_probe_hba()` optionally performs a quirk-driven reset/reinit after max gear switch, then sets active ICC level, enables WriteBooster, writes exception-event control if needed, and configures auto-hibern8.
9. The chunk does not include `ufshcd_async_scan()` body except the following function header is visible after the boundary. That later function calls `ufshcd_probe_hba(true)`, processes results, adds LUs, and drops runtime PM.

## SCSI Command Submission Flow

- `ufshcd_queuecommand()` is the SCSI midlayer entry point in this chunk. It gates commands based on `hba->ufshcd_state`:
  - `OPERATIONAL` accepts commands.
  - `EH_SCHEDULED_NON_FATAL` returns host busy if EH is active.
  - `EH_SCHEDULED_FATAL` may fail PM-originating commands with `DID_BAD_TARGET` and set `force_reset`.
  - `RESET` returns host busy.
  - `ERROR` completes commands with `DID_ERROR`.
- Accepted commands call `ufshcd_hold()` to ungate clocks/link, initialize the LRB, compose a SCSI UPIU, map SG to PRDT, fill crypto PRDT metadata, map to MCQ hardware queue if enabled, and submit via `ufshcd_send_command()`.
- `ufshcd_setup_scsi_cmd()` initializes UPIU LUN, crypto context, interrupt behavior, abort-skip flag, descriptor header, CDB, expected transfer length, and response UPIU buffer.
- `ufshcd_send_command()` records monitoring timestamps, emits tracepoints, starts clock-scaling busy accounting, informs the monitor for matching read/write commands, and then:
  - In MCQ mode, copies the prepared transfer descriptor into the hardware submission queue under `hwq->sq_lock`.
  - In SDB mode, calls optional variant `setup_xfer_req`, sets `outstanding_reqs`, and writes the transfer request doorbell.
- Reserved internal commands use `ufshcd_queue_reserved_command()` and skip the normal SCSI setup path after the dev-management command has already been composed.

## Completion And Interrupt Flow

- Hard IRQ entry is `ufshcd_intr()`. If MCQ is disabled or ESI is disabled and there is no active UIC command, it wakes the threaded handler. Otherwise it reads and clears interrupt status and dispatches immediately.
- `ufshcd_threaded_intr()` loops up to `hba->nutrs` times to handle races where requests complete one by one after status is read.
- `ufshcd_sl_intr()` dispatches UIC completions, errors, task-management completions, transfer completions, MCQ completion queue events, and MCQ interrupt aggregation events.
- `ufshcd_uic_cmd_compl()` completes synchronous UIC commands through `cmd->done` and power-mode/hibern8 async operations through `hba->uic_async_done`.
- SDB transfer completion uses `ufshcd_poll()` to compare doorbell bits against `outstanding_reqs`, clear completed bits, skip polled requests if in interrupt context, and call `__ufshcd_transfer_req_compl()`.
- MCQ transfer completion polls CQEs per hardware queue using MCQ helpers. Force completion is available during reset to requeue commands that do not have CQEs after controller reset.
- `ufshcd_compl_one_cqe()` converts OCS and UPIU response status into SCSI result, updates monitor stats, releases SG/crypto/clock resources for SCSI commands, traces query completions for reserved commands, then calls `scsi_done()`.
- `ufshcd_transfer_rsp_status()` handles residual count, OCS success/requeue/error mapping, exception-event scheduling, and detailed diagnostics. It treats some broken-controller OCS fatal reports as success when response/status are valid under `UFSHCD_QUIRK_BROKEN_OCS_FATAL_ERROR`.

## Device-Management Query Flow

- All standard flag/attribute/descriptor accesses flow through `ufshcd_dev_man_lock()`, which holds clocks, locks `dev_cmd.lock`, and takes a read lock on `clk_scaling_lock`.
- `ufshcd_exec_dev_cmd()` allocates the single reserved internal command, composes a NOP/query UPIU, executes the request synchronously through the block layer, parses OCS, and then validates/copies the response through `ufshcd_dev_cmd_completion()`.
- `ufshcd_query_flag()`, `ufshcd_query_attr()`, and `__ufshcd_query_descriptor()` build UFS query OSF fields and select standard read/write request functions. Retry wrappers use `QUERY_REQ_RETRIES`.
- `ufshcd_read_desc_param()` reads a full descriptor into caller storage or a temporary buffer, validates descriptor length/type, and copies the requested parameter slice.
- `ufshcd_read_string_desc()` reads UTF-16 string descriptors and either converts them to sanitized ASCII/UTF-8-ish strings via `utf16s_to_utf8s()` or returns raw descriptor data.
- `ufshcd_exec_raw_upiu_cmd()` exposes raw NOP/query/TMF requests to the BSG/raw layer; the caller is responsible for forming valid UPIU content.
- `ufshcd_advanced_rpmb_req_handler()` sends advanced RPMB requests over the dev-management reserved command path, supports EHS payloads, optional PRDT data, and returns either transport error or RPMB UPIU result.

## UIC, Link, And Power-Mode Flow

- `ufshcd_send_uic_cmd()` serializes UIC commands with `uic_cmd_mutex`, holds clocks, optionally delays for controller quirks, enables UIC command-completion interrupt, dispatches MMIO arguments/opcode, and waits up to `uic_cmd_timeout`.
- `ufshcd_uic_pwr_ctrl()` is the special path for commands whose final completion is indicated by UFS power/hibern8 interrupt bits. It disables normal UIC command-completion interrupt, waits on `uic_async_done`, checks UPMCRS, dumps diagnostics on failure, and schedules EH if the link breaks outside PM.
- Link startup (`ufshcd_link_startup()`) calls variant pre/post hooks, issues DME_LINK_STARTUP with retries, checks `DEVICE_PRESENT`, optionally repeats link startup to activate a non-active device, initializes POR power info, applies broken-LCC workaround, clears PA error once after line reset, and makes HBA operational.
- Power-mode discovery (`ufshcd_get_max_pwr_mode()`) reads connected lane counts, max HS/PWM gears from local and peer MIBs, validates lane symmetry, chooses FAST/FASTAUTO or SLOW modes, and caches max parameters.
- Power-mode change configures RX/TX gear, lanes, termination, HS series, and default UniPro timeout values before issuing `PA_PWRMODE`. Variant hooks can negotiate and be notified through `ufshcd_config_pwr_mode()` / `ufshcd_change_power_mode()`.
- Hibern8 entry/exit use the async UIC power-control path with variant pre/post notifications and update `last_hibern8_exit_tstamp` and `hibern8_exit_cnt`.
- Auto-hibern8 writes `hba->ahit` to `REG_AUTO_HIBERNATE_IDLE_TIMER` when supported; runtime updates take a PM reference and hold clocks if the device WLUN is active.

## Clock Gating And Scaling Flow

- Clock gating is request-count driven. `ufshcd_hold()` increments `active_reqs`, cancels or waits for gate/ungate work, powers regulators/clocks up, enables IRQs, and exits hibern8 if gating uses hibern8.
- `__ufshcd_release()` decrements `active_reqs`, checks pending UIC/TMF work and operational state, and queues delayed gate work.
- `ufshcd_gate_work()` waits until no active requests and no SCSI/UIC/TMF activity, optionally enters hibern8, disables IRQs and clocks, lowers HBA regulator state, and marks clocks off unless an ungate request raced.
- Clock scaling is devfreq-driven. It quiesces the tagset, waits for pending commands, locks `wb_mutex` and `clk_scaling_lock`, holds clocks, scales gear down before clocks when reducing frequency, scales clocks before gear when increasing, and toggles WriteBooster based on gear threshold.
- Sysfs store handlers for `clkscale_enable`, `clkgate_delay_ms`, and `clkgate_enable` are implemented here, but the final device attribute groups and driver template are outside this chunk.
- Busy accounting increments on command issue and decrements on command release; devfreq status snapshots report current frequency, total window time, and busy time.

## Error Handling And Recovery Flow

- Interrupt-side error handling stores raw interrupt bits in `hba->errors`, decodes UIC layer registers into `hba->uic_error`, updates event history, marks auto-hibern8 failures as broken link, copies errors into sticky `saved_err` / `saved_uic_err`, dumps diagnostics for severe cases, and schedules EH work.
- `ufshcd_schedule_eh_work()` moves state to fatal or nonfatal scheduled EH and queues `hba->eh_work` unless already in `ERROR`.
- `ufshcd_err_handler()` is the main recovery worker. It:
  - Handles PM-in-progress recovery specially through `ufshcd_link_recovery()`.
  - Serializes with `host_sem`, checks whether handling should stop, resumes enough power/clock/IRQ state for recovery, quiesces the tagset, cancels exception-event work, and marks EH in progress.
  - Completes already-cleared requests, optionally filters recoverable DL NAC errors by sending NOP OUT, prints diagnostics for fatal/UIC errors, and decides between abort-all, power-mode restore, or full reset.
  - Uses `ufshcd_abort_all()` for nonfatal cleanup, which issues task aborts and clears task-management doorbells.
  - Uses `ufshcd_reset_and_restore()` for fatal/broken-link/force-reset cases. This resets the device, stops/enables the HBA, reruns `ufshcd_device_init(false)` and `ufshcd_probe_hba(false)`, reports SCSI bus reset, and restores sticky errors on failure.
  - Restores command processing, clock scaling, PM references, and state on exit.
- SCSI EH abort flow (`ufshcd_abort()`) checks outstanding state, emits diagnostics, avoids illegal aborts to the UFS device WLUN by scheduling full EH, delegates to MCQ abort if MCQ is enabled, otherwise uses `ufshcd_try_to_abort_task()` or `ufshcd_clear_cmd()` and releases command resources if successful.
- Logical-unit reset (`ufshcd_eh_device_reset_handler()`) sends `UFS_LOGICAL_RESET`, then clears all pending commands for the same SCSI LUN.
- Host reset handler (`ufshcd_eh_host_reset_handler()`) schedules and flushes `eh_work` except during PM operations, where it directly calls link recovery to avoid deadlock.

## Device Feature Discovery

- Geometry descriptor parsing sets `max_lu_supported` and RPMB IO size.
- Device descriptor parsing fills manufacturer ID, UFS spec version, queue depth, RTT capability, HID support, model string, unique device ID, and LUN availability.
- Unique device ID combines manufacturer ID, spec version, model, raw serial as hex, device version, and manufacture date. The comment states this format is ABI with secure world.
- Device quirks are applied from the built-in table and then variant hooks. UniPro tuning applies PA_TACTIVATE, host PA_TACTIVATE, PA_HIBERN8TIME, and TX EQ settings.
- WriteBooster probing checks spec version/extended feature support, WB type, shared/dedicated allocation, preservation mode, and WB lifetime. It clears `UFSHCD_CAP_WB_EN` if support is absent or unusable.
- Temperature notification probing enables exception events and hwmon support when low/high temperature notification bits are present.
- UFS 4.1 device-level exception probing initializes an atomic counter and enables the corresponding exception event.
- RTC init determines absolute versus relative RTC baseline and disables periodic RTC updates by default. Delayed RTC work only writes seconds when device/HBA are idle and active.
- Active ICC level is derived from the power descriptor and regulator current limits, then written to `QUERY_ATTR_IDN_ACTIVE_ICC_LVL`.

## MCQ Handling

- MCQ support is controlled by hardware capability plus the `use_mcq_mode` module parameter.
- `ufshcd_map_queues()` maps SCSI blk-mq queue maps; without MCQ it uses one default queue and one poll queue sharing queue offset 0.
- `ufshcd_alloc_mcq()` obtains host MAC/tag count, initializes MCQ, reallocates SDB UCDL/UTRDL memory if MCQ needs a different `nutrs`, allocates MCQ memory, and adjusts `host->can_queue`.
- `ufshcd_config_mcq()` configures ESI through variant ops, makes queues operational, configures MAC, and logs queue counts/depth.
- MCQ submission copies prepared descriptors into SQ entries; completion polls CQEs from hard IRQ, threaded IRQ, poll path, and reset force-completion paths.
- Several MCQ helper definitions are outside this source file or outside this chunk (`ufshcd_mcq_*` family), so behavior here depends on those implementations for queue memory, SQ/CQ locking, abort, poll, and cleanup semantics.

## Dependencies

- Linux kernel subsystems: SCSI midlayer, block multiqueue, runtime PM, devfreq/OPP, clk framework, regulator framework, workqueues, IRQ handling, DMA coherent allocation, sysfs, debugfs/hwmon hooks, tracepoints, and QoS.
- UFS/UFSHCI definitions: register offsets and bit masks, UPIU layout, query descriptors/attributes/flags, UniPro MIB attributes, task-management opcodes, UFS power modes, WriteBooster fields, exception-event masks, MCQ registers, and crypto descriptor support.
- Local headers and modules: `ufshcd-priv.h`, `ufs-sysfs.h`, `ufs-debugfs.h`, `ufs-fault-injection.h`, `ufs_bsg.h`, `ufshcd-crypto.h`, `ufs_trace.h`, UFS quirks, and UniPro definitions.
- Variant hooks through `ufshcd_vops_*` are pervasive for clock scaling, HCE, link startup, hibern8, power negotiation, quirks, event notifications, SCSI device config, DME behavior, and MCQ/ESI configuration.
- External functions visible but not defined in this chunk include regulator/clock setup functions declared near the top and implemented after the chunk, plus MCQ helpers, crypto helpers, BSG/RPMB/hwmon/debugfs helpers, and PM wrappers.

## Risks And Edge Cases

- The file relies on strict lock ordering across `host_sem`, `host_lock`, `dev_cmd.lock`, `uic_cmd_mutex`, `clk_scaling_lock`, `wb_mutex`, `outstanding_lock`, and queue locks. Deadlock avoidance is explicit in PM/EH paths but fragile.
- UIC command timeout handling has races: a command can complete just after timeout, so both `ufshcd_wait_for_uic_cmd()` and `ufshcd_uic_pwr_ctrl()` re-check `cmd_active`.
- Query descriptor reads trust device-reported lengths after initial buffer bounds checks. Descriptor type/offset validation helps, but malformed devices can still trigger error paths throughout probe.
- Clock gating can race with hibern8 and ungate/gate work. The state machine uses locks, delayed work cancellation, and work flushing, but incorrect `active_reqs` accounting would leave clocks stuck on/off.
- Clock scaling changes both link gear and clocks. Failures attempt rollback, but rollback can also fail; WriteBooster toggling depends on final gear and may be left disabled/enabled unexpectedly if repeated failures occur.
- Error handling intentionally suppresses some logs while clearing commands and can re-enter retry loops up to `MAX_ERR_HANDLER_RETRIES` or `MAX_HOST_RESET_RETRIES`. Persistent failures end in `UFSHCD_STATE_ERROR`.
- SDB completion uses doorbell snapshots and `outstanding_reqs`; lost interrupts are handled by abort path if doorbell cleared without notification, but races are subtle.
- MCQ force completion requeues commands without CQEs after reset. Correctness depends on MCQ helper locking and blk-mq request state checks outside this chunk.
- `ufshcd_advanced_rpmb_req_handler()` returns `err ? : result`; `result` is assigned only when no error and completion parsing succeeds. The visible path appears to assign `result` inside the no-error block, but the variable is not initialized at declaration, so changes around that block must preserve assignment before return.
- `ufshcd_create_device_id()` embeds model and serial-derived fields into an ABI string. Changing format risks secure-world compatibility.
- Device quirk tables and variant hooks can radically alter behavior; review must consider platform-specific `vops` implementations.
- `ufshcd_update_rtc()` assumes real time does not precede baseline; it skips writes if RPM is not active. Relative RTC baseline changes after successful writes, so timekeeping behavior depends on update cadence configured elsewhere.

## Unresolved Cross-Chunk References

- `ufshcd_async_scan()` begins immediately after this chunk and drives the normal asynchronous probe flow by calling `ufshcd_probe_hba(true)`, processing results, adding LUs, and dropping PM references.
- The SCSI host template that wires `ufshcd_queuecommand()`, `ufshcd_abort()`, reset handlers, timeout handling, queue mapping, poll, and device init/configure/destroy callbacks is after this chunk.
- Regulator and clock setup functions declared in this chunk (`ufshcd_setup_clocks()`, `ufshcd_setup_vreg()`, `ufshcd_setup_hba_vreg()`, `ufshcd_config_vreg_hpm()`, `ufshcd_hba_vreg_set_lpm()`, `ufshcd_hba_vreg_set_hpm()`) are implemented after line 9438.
- PM suspend/resume flows that consume `ufs_pm_lvl_states[]`, `ufshcd_set_dev_pwr_mode()`, link state transitions, and `ufshcd_probe_hba(false)` during resume are outside this chunk.
- Host allocation/init/remove and module registration are outside this chunk; they initialize many fields used here, including locks, workqueues, IRQ handlers, tag sets, MCQ mode, runtime PM, sysfs groups, and variant params.
- MCQ helper implementations are external to this chunk. Queue cleanup, ESI setup, CQ polling, SQ cleanup, MAC config, and MCQ abort semantics must be reconciled with other files/chunks.
- Crypto helper behavior is external. This chunk prepares and clears crypto descriptor state but depends on `ufshcd_hba_init_crypto_capabilities()`, `ufshcd_prepare_lrbp_crypto()`, `ufshcd_prepare_req_desc_hdr_crypto()`, `ufshcd_crypto_fill_prdt()`, `ufshcd_crypto_clear_prdt()`, and `ufshcd_crypto_register()`.
- BSG, RPMB, hwmon, debugfs, sysfs, fault injection, and variant operations are invoked but not defined here.


### chunk_6ef2f447ebed_0002 lines 9439-11498

# Chunk Research: chunk_6ef2f447ebed_0002

Source path: `sources/linux/drivers/ufs/core/ufshcd.c`
Line range: 9439-11498

## Scope

This chunk covers the tail end of UFS core initialization and teardown logic. It includes asynchronous device scanning, SCSI host template wiring, regulator and clock setup helpers, host-controller power-up/power-down, device/link power-state transitions, runtime/system suspend and resume callbacks, shutdown and remove paths, SCSI host allocation, MCQ/SDB host registration, the main `ufshcd_init()` bring-up sequence, suspend-prepare coordination, WLUN driver registration, compile-time UPIU/request-header layout checks, and module init/exit metadata.

The range starts immediately after the documentation comment for `ufshcd_async_scan()`, so the complete function body is visible but the opening comment text is not. The range ends at module metadata for the generic UFS host controller core.

## APIs And Entry Points

### SCSI and WLUN integration

- `ufshcd_async_scan(data, cookie)` resumes initialization after `ufshcd_init()`: it serializes with `host_sem`, calls `ufshcd_probe_hba(hba, true)`, processes the probe result, adds logical units through `ufshcd_add_lus()`, then releases the runtime PM reference acquired earlier by `ufshcd_init()`.
- `ufshcd_eh_timed_out(scmd)` is the SCSI timeout callback. During normal operation it returns `SCSI_EH_NOT_HANDLED`; during system suspend it performs `ufshcd_link_recovery()` directly to avoid deadlock between START STOP UNIT power-mode changes and SCSI error handling.
- `ufshcd_driver_template` defines the generic `scsi_host_template`: queueing, polling, reserved-command support, device init/configure/destroy hooks, queue-depth changes, abort/device reset/host reset handlers, timeout handler, scatter-gather limits, reserved command count, host tagset use, and sysfs groups.
- `ufshcd_wl_probe()` accepts only the UFS device WLUN, initializes block runtime PM for its queue, sets zero autosuspend delay, and allows PM.
- `ufshcd_wl_remove()` forbids runtime PM for the WLUN device.
- `ufs_dev_wlun_template` registers a `scsi_driver` named `ufs_device_wlun` with probe/remove/shutdown and PM callbacks.

### Exported host lifecycle APIs

- `ufshcd_get_vreg(dev, vreg)` obtains a named regulator with `devm_regulator_get()` and is exported GPL.
- `ufshcd_remove(hba)` removes hwmon, BSG, RPMB, sysfs nodes, delayed work, TMF queues/tag sets, SCSI host registration, interrupts, HBA hardware, and host power/resources. It is exported GPL.
- `ufshcd_alloc_host(dev, hba_handle)` allocates a `Scsi_Host` with private `struct ufs_hba`, registers a devres cleanup action, initializes basic HBA defaults, and returns the HBA pointer. It is exported.
- `ufshcd_init(hba, mmio_base, irq)` is the main controller initialization entry point and is exported GPL.
- `ufshcd_resume_complete(dev)`, `__ufshcd_suspend_prepare(dev, rpm_ok_for_spm)`, and `ufshcd_suspend_prepare(dev)` coordinate runtime-PM references around system suspend and are exported.
- Under PM configuration, `ufshcd_system_suspend()`, `ufshcd_system_resume()`, `ufshcd_system_freeze()`, `ufshcd_system_restore()`, `ufshcd_system_thaw()`, `ufshcd_runtime_suspend()`, and `ufshcd_runtime_resume()` are exported controller PM callbacks.

### Local resource helpers

- Regulator helpers: `ufshcd_config_vreg_load()`, `ufshcd_config_vreg_lpm()`, `ufshcd_config_vreg_hpm()`, `ufshcd_config_vreg()`, `ufshcd_enable_vreg()`, `ufshcd_disable_vreg()`, `ufshcd_setup_vreg()`, `ufshcd_setup_hba_vreg()`, `ufshcd_init_vreg()`, and `ufshcd_init_hba_vreg()`.
- Clock helpers: `ufshcd_setup_clocks()`, `ufshcd_parse_ref_clk_property()`, and `ufshcd_init_clocks()`.
- Variant hooks: `ufshcd_variant_hba_init()` and `ufshcd_variant_hba_exit()` wrap `hba->vops`.
- Host power helpers: `ufshcd_hba_init()` and `ufshcd_hba_exit()`.
- Device/link PM helpers: `ufshcd_execute_start_stop()`, `ufshcd_set_dev_pwr_mode()`, `ufshcd_link_state_transition()`, `ufshcd_vreg_set_lpm()`, `ufshcd_vreg_set_hpm()`, `ufshcd_hba_vreg_set_lpm()`, and `ufshcd_hba_vreg_set_hpm()`.
- WLUN PM core helpers: `__ufshcd_wl_suspend()` and `__ufshcd_wl_resume()`.
- DMA and host registration helpers: `ufshcd_set_dma_mask()`, `ufshcd_devres_release()`, `ufshcd_queue_tmf()`, `ufshcd_tmf_ops`, and `ufshcd_add_scsi_host()`.
- Module init helpers: `ufshcd_check_header_layout()`, `ufshcd_core_init()`, and `ufshcd_core_exit()`.

## Control Flow

### Initialization path

`ufshcd_alloc_host()` first creates the SCSI host and establishes minimal HBA state: `host`, `dev`, invalid reference-clock frequency, NOP timeout, SG-entry size, clock-list head, and `outstanding_lock`.

`ufshcd_init()` then performs the full bring-up:

1. Stores `hba` in device driver data before registering callbacks that use `dev_get_drvdata()`.
2. Validates and stores MMIO base and IRQ, assigns default variant parameters, initializes clock-gating and PM-QoS synchronization state, default runtime/system PM levels, and default VCC-off delay.
3. Calls `ufshcd_hba_init()`, which initializes HBA regulator, enables HBA power, initializes clocks, resolves reference-clock frequency, enables clocks, initializes and enables UFS device regulators, runs variant init, initializes debugfs/fault injection, and marks `is_powered`.
4. Reads controller capabilities, version, interrupt mask, DMA mask, allocates host memory, configures LRB memory, and populates SCSI host queue limits.
5. Creates the error-handler workqueue, initializes work items, semaphores, mutexes, write-booster mutex, clock scaling lock, clock gating, and clock scaling.
6. Clears pending interrupts, disables interrupt delivery, registers the threaded IRQ, resets the attached device, initializes crypto, and enables the HBA.
7. Initializes delayed work, default auto-hibern8 timer, adds the SCSI host through `ufshcd_add_scsi_host()`, and takes a runtime PM reference to block autosuspend until async scan completes.
8. Assumes the device was not exclusively pre-boot suspended, marks the UFS device active, starts the link, optionally configures MCQ, skips or performs physical/device initialization, processes probe result, adds sysfs nodes, records the DME QoS sysfs dirent, schedules `ufshcd_async_scan()`, enables async suspend, initializes PM QoS, and returns.

Failure paths in `ufshcd_init()` funnel to `out_disable`, mark IRQ disabled, call `ufshcd_hba_exit()`, and normalize positive errors to `-EIO`.

`ufshcd_async_scan()` later repeats HBA/device probing under `host_sem`, calls `ufshcd_add_lus()` on success, and drops the runtime PM hold from `ufshcd_init()`.

### SCSI host registration

`ufshcd_add_scsi_host()` requires `host->can_queue` and `host->cmd_per_lun` to be initialized. If MCQ is supported it enables MCQ and tries `ufshcd_alloc_mcq()`. Allocation failure downgrades to SDB mode by disabling MCQ, clearing global `use_mcq_mode`, and continuing. If MCQ is unavailable and legacy single-doorbell mode is unsupported, initialization fails. After `scsi_add_host()`, it creates a minimal blk-mq tag set and queue for task-management functions. `ufshcd_queue_tmf()` is intentionally unusable and warns if invoked; the queue exists to satisfy blk-mq allocation requirements.

### Runtime and system PM

`__ufshcd_wl_suspend()` maps the requested PM operation to a target UFS device power mode and UIC link state. Runtime/system PM use `rpm_lvl` or `spm_lvl`; shutdown forces `UFS_POWERDOWN_PWR_MODE` and `UIC_LINK_OFF_STATE`.

The suspend flow:

1. Marks `pm_op_in_progress`, holds the host, marks clock gating suspended, and suspends clock scaling if supported.
2. If the requested state is fully active, disables auto BKOPS, flushes exception-event work, and runs vendor POST suspend.
3. If the device/link are already at target states, jumps to re-enable scaling.
4. Requires both device and link to be active before low-power transition. If not active, it triggers or waits for error recovery and returns `-EBUSY`.
5. For runtime PM, either allows BKOPS during suspend or disables auto BKOPS, then marks `b_rpm_dev_flush_capable` when active device power must be retained for BKOPS or Write Booster flush during Hibern8/auto-Hibern8.
6. Flushes exception-event work, cancels RTC update work, invokes vendor PRE suspend, optionally sends START STOP UNIT through `ufshcd_set_dev_pwr_mode()`, and transitions the link with `ufshcd_link_state_transition()`.
7. Runs vendor POST suspend, or on failure tries to restore link/device active state, re-enable clock scaling, clear flush-capable state, update event history, release the hold, and clear `pm_op_in_progress`.

`__ufshcd_wl_resume()` runs vendor resume, exits Hibern8 or performs reset-and-restore for link-off state, restores active device power with START STOP UNIT if needed, updates timestamp/RTC work, manages auto BKOPS, restores exception-event control, re-enables clock scaling, cancels RPM flush recheck, configures auto-Hibern8, and clears PM state. Error recovery tries to restore the old link state and calls vendor suspend callbacks to unwind.

`ufshcd_wl_suspend()` and `ufshcd_wl_resume()` are WLUN-level system PM callbacks. System suspend takes `host_sem` and sets `system_suspending`; on successful suspend it deliberately leaves `host_sem` held until WLUN resume clears `system_suspending` and releases it. Runtime WLUN callbacks just call the internal suspend/resume helpers and trace timing/state.

Controller-level `ufshcd_suspend()` disables IRQs, disables clocks, updates clock-gating state, sets UFS rails and HBA rail to low-power mode where possible, and updates PM QoS. `ufshcd_resume()` reverses that order by enabling HBA rail, UFS rails, clocks, and IRQs.

### Shutdown, remove, and hibernate restore

`ufshcd_wl_shutdown()` sets `shutting_down`, forces runtime resume, quiesces the WLUN, marks other SCSI devices offline, runs shutdown suspend, then fully suspends controller resources if the device is powered off and the link is off. It finally clears `is_powered`.

`ufshcd_remove()` obtains a runtime PM reference if the WLUN exists, removes ancillary interfaces, cancels work, tears down TMF blk-mq objects, removes the SCSI host, disables interrupts, stops the HBA, and exits HBA resources.

`ufshcd_system_restore()` first resumes normally, then rewrites UTRL and UTMRL base address registers from saved DMA addresses and reads back the last register to order the writes before new commands are queued.

### Module registration

`ufshcd_core_init()` validates compile-time header layout assumptions, initializes UFS debugfs, and registers the WLUN SCSI driver. If SCSI driver registration fails, it exits debugfs. `ufshcd_core_exit()` exits debugfs and unregisters the WLUN driver. The module declares a soft dependency on `governor_simpleondemand`.

## State And Data Effects

- `ufs_hba_vps` provides default variant parameters: HBA enable delay, Write Booster flush threshold, devfreq polling/status callbacks, and simple-ondemand thresholds.
- `ufshcd_setup_clocks()` mutates each `ufs_clk_info.enabled`, possibly changes `hba->clk_gating.state` to `CLKS_ON`, emits clock-gating traces, calls variant clock hooks, and updates PM QoS if clock scaling is unsupported.
- `ufshcd_init_clocks()` populates `clki->clk`, parses `ref_clk`, sets clock rates to `max_freq`, stores `curr_freq`, and optionally sets the highest OPP rate.
- Regulator helpers mutate `ufs_vreg.reg` and `ufs_vreg.enabled`, set regulator load in microamps, enable/disable regulators, and honor `always_on`.
- `ufshcd_hba_init()` and `ufshcd_hba_exit()` own `hba->is_powered` and the ordered lifetime of PM QoS, clock scaling, clock gating, error-handler workqueue, debugfs, variant state, regulators, clocks, HBA regulator, device descriptor, and `dme_qos_sysfs_handle`.
- `ufshcd_set_dev_pwr_mode()` obtains the device WLUN under `host_lock`, sets `host->eh_noresume` while sending START STOP UNIT with `BLK_MQ_REQ_PM`, updates `hba->curr_dev_pwr_mode` on success, and prints sense data on positive SCSI results.
- `ufshcd_link_state_transition()` mutates `hba->uic_link_state` indirectly through `ufshcd_set_link_hibern8()` or `ufshcd_set_link_off()` and may stop the HBA when transitioning link off.
- `ufshcd_vreg_set_lpm()` and `ufshcd_vreg_set_hpm()` apply power-rail policy based on device power state, link state, LU power-on write-protect, quirks, and Write Booster/BKOPS-related retention needs.
- PM flows mutate `pm_op_in_progress`, `clk_gating.is_suspended`, `dev_info.b_rpm_dev_flush_capable`, `is_sys_suspended`, `system_suspending`, `complete_put`, and `shutting_down`; they schedule/cancel `rpm_dev_flush_recheck_work` and `ufs_rtc_update_work`.
- `ufshcd_add_scsi_host()` mutates `mcq_enabled` through MCQ helpers, may globally set `use_mcq_mode = false`, sets `scsi_host_added`, initializes `tmf_tag_set`, `tmf_queue`, and allocates `tmf_rqs`.
- `ufshcd_init()` initializes many persistent HBA fields: `mmio_base`, `irq`, `vps`, PM levels, delays, capabilities, UFS version, interrupt mask, SCSI host queue limits, work items, synchronization primitives, IRQ state, auto-Hibern8 timer, UFS device/link state, `ufshcd_state`, sysfs handles, and PM QoS.
- `ufshcd_check_header_layout()` has no runtime state effect in successful builds; it creates build-time assertions about packed bitfield byte layout for `request_desc_header` and `utp_upiu_header`.

## Dependencies

This chunk depends on kernel subsystems and UFS-core helpers defined outside the range:

- Linux SCSI mid-layer: `Scsi_Host`, `scsi_host_template`, `scsi_cmnd`, `scsi_device`, `scsi_execute_cmd()`, SCSI EH callbacks, device states, `scsi_add_host()`, `scsi_remove_host()`, `scsi_register_driver()`, and WLUN device handling.
- Block layer and blk-mq: reserved command handling, polling, request queues, `blk_mq_tag_set`, `blk_mq_alloc_tag_set()`, `blk_mq_alloc_queue()`, and queue runtime PM.
- Runtime/system PM: `pm_runtime_*`, `dev_pm_ops`, suspend/restore callbacks, async suspend, device power locks, and resume-complete sequencing.
- Regulator, clock, OPP, DMA, IRQ, workqueue, sysfs, debugfs, fault-injection, hwmon, BSG, RPMB, crypto, and tracepoint APIs.
- UFS state helpers outside this range: device/link state predicates and setters, BKOPS, Write Booster, auto-Hibern8, clock gating/scaling, PM QoS, host reset/restore, link startup, HBA enable/stop, descriptor/device-parameter initialization, exception-event handling, RTC work, MCQ allocation/configuration, and error recovery.
- Variant-operation hooks in `hba->vops`: clock setup, init/exit, suspend/resume, DMA mask selection, and any platform-specific behavior.
- Data structure definitions for `struct ufs_hba`, `struct ufs_vreg`, `struct ufs_clk_info`, `struct request_desc_header`, `struct utp_upiu_header`, UFS enums, PM levels, link states, UFSHCI registers, and quirks/capability constants.

## Risks And Invariants

- `ufshcd_wl_suspend()` holds `host_sem` across successful system suspend and relies on `ufshcd_wl_resume()` to release it. Any new path that returns success after taking `host_sem` must preserve that handoff.
- `ufshcd_eh_timed_out()` assumes that during system suspend there are no outstanding TMFs and the only pending command is START STOP UNIT. Violating that assumption could make direct link recovery unsafe.
- Power sequencing is strict. HBA regulator, clocks, UFS device rails, reference-clock delay, VCC-off delay, and link/device states are ordered to satisfy hardware requirements and platform quirks.
- Regulator low-power transitions intentionally ignore some errors while the device is already in a low-power state. That is power-saving policy, but it can hide rail-control failures until resume.
- `ufshcd_setup_clocks()` skips disabling clocks marked `keep_link_active` while the link is active. Incorrect clock metadata can break link retention or prevent power savings.
- Runtime suspend must not put the device to sleep when auto BKOPS or Write Booster flush requires the device to stay active. This is tracked through `b_rpm_dev_flush_capable` and delayed recheck work.
- Transitioning to link-off first enters Hibern8 and then stops the HBA. DeepSleep assumes link-off and may require device reset on unwind/resume.
- START STOP UNIT is sent to `ufs_device_wlun` with `SCMD_FAIL_IF_RECOVERING` and `eh_noresume` set. Error paths convert positive SCSI results to `-EIO` and may trigger UFS error recovery to avoid hung I/O.
- `ufshcd_add_scsi_host()` can downgrade MCQ allocation failure to SDB mode, but if legacy doorbell support is absent initialization must fail. The global `use_mcq_mode` mutation is a broad side effect.
- `ufshcd_init()` schedules async scan only after sysfs nodes and initial probe processing succeed. It also takes a PM reference before the initial link/device probe path and depends on `ufshcd_async_scan()` to drop it.
- `ufshcd_remove()` destroys `tmf_queue` and frees `tmf_tag_set` unconditionally. It assumes these objects have been initialized along all remove paths that call this function.
- `ufshcd_alloc_host()` calls `dev_err(dev, ...)` even when `dev` is `NULL`; whether that is safe depends on `dev_err()` handling a null device pointer in the local kernel configuration.
- `ufshcd_check_header_layout()` is skipped for GCC before version 10 because older compilers cannot constant-fold sub-byte bitfields. Layout assumptions therefore are not compile-time-checked for those compilers.
- Error unwinding in `__ufshcd_wl_suspend()` and `__ufshcd_wl_resume()` is intentionally best-effort. Failed restore paths may leave state recovery to later error handling.

## Unresolved Cross-Chunk References

- The documentation comment before `ufshcd_async_scan()` begins before line 9439, so the full docstring for that function is outside this chunk.
- `ufshcd_toggle_vreg()` is used heavily but not defined in this range; exact enable/disable dispatch behavior must be resolved in an earlier chunk.
- Most SCSI callbacks named in `ufshcd_driver_template` are defined outside this range, including queueing, polling, abort/reset handlers, device configuration, and clock-scaling devfreq callbacks.
- The UFS state-machine helpers used here, including device/link predicates and setters, BKOPS, Write Booster, auto-Hibern8, error recovery, reset/restore, link startup, probe processing, and logical-unit addition, are outside this chunk.
- The `struct ufs_hba` layout and fields mutated here are declared outside this source range, so ownership and locking requirements for fields like `rpm_lvl`, `spm_lvl`, `is_powered`, `complete_put`, `system_suspending`, `clk_gating`, and `dev_info` need header/adjacent-source context.
- `ufshcd_hba_capabilities()`, memory allocation/configuration, crypto initialization, MCQ support/allocation/configuration, and host controller enable behavior are cross-chunk dependencies of `ufshcd_init()`.
- The PM callback registration for the controller device itself is not visible here; this chunk only defines/export callbacks and registers the WLUN SCSI driver.
- Module users and platform-specific UFS host drivers that call `ufshcd_alloc_host()`, `ufshcd_init()`, `ufshcd_remove()`, and the exported PM helpers are outside this chunk.

