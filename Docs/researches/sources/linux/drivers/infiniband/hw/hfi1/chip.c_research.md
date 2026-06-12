# Research: sources/linux/drivers/infiniband/hw/hfi1/chip.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5941c796f16c_0001: lines 1-8252
- chunk_c0f6bf4ec98b_0002: lines 8253-15444

## Synthesized Findings

### chunk_5941c796f16c_0001 lines 1-8252

# Chunk Research: chunk_5941c796f16c_0001

Source path: `sources/linux/drivers/infiniband/hw/hfi1/chip.c`
Line range: 1-8252

## Scope

This chunk covers the beginning of the HFI1 chip-specific driver implementation through the interrupt-source dispatch table declaration. It includes module parameters, register/error/counter metadata tables, CSR access helpers, counter accessor plumbing, first-level error interrupt handlers, LCB/8051 ownership control, link bring-up/down workqueue handlers, freeze recovery, link-width/CRC negotiation, DCC/LCB/8051 interrupt handling, and receive/SDMA/send-credit interrupt handlers. The chunk ends immediately after `is_table[]` and before the comment introducing the generic interrupt-source interrupt routine.

## APIs and Exports

- Module parameters exposed from this chunk:
  - `num_vls`, default `HFI1_MAX_VLS_SUPPORTED`, controls virtual lane count.
  - `rcv_intr_timeout`, default about 840 ns, controls receive interrupt mitigation timeout.
  - `rcv_intr_count`, default 16, controls receive interrupt mitigation count.
  - `link_crc_mask`, default `SUPPORTED_CRCS`, controls enabled link CRC modes.
  - `loopback`, named module parameter, selects serdes or external cable loopback.
- Global tunables visible without module parameter registration in this chunk include `rcv_intr_dynamic`, `quick_linkup`, and static controls `crc_14b_sideband` and `use_flr`.
- Public functions defined in this line range:
  - `read_csr()`, `write_csr()`, and `get_csr_addr()` abstract CSR BAR offset access, selecting `kregbase1` or `kregbase2` via `dd->base2_start`.
  - `get_all_cpu_total()` sums a per-CPU software counter across possible CPUs.
  - `is_ax()` and `is_bx()` classify chip revisions from `dd->revision`.
  - `is_urg_masked()` reads the interrupt mask for a receive context urgent interrupt.
  - `acquire_lcb_access()` and `release_lcb_access()` arbitrate host/8051 access to LCB CSRs.
  - `set_up_vau()`, `set_up_vl15()`, and `reset_link_credits()` program send credit allocation units and VL15/global credit state.
  - Workqueue entry points: `handle_sma_message()`, `handle_freeze()`, `handle_link_up()`, `handle_link_down()`, `handle_link_bounce()`, `handle_verify_cap()`, and `handle_link_downgrade()`.
  - `start_freeze_handling()` starts SPC freeze recovery from interrupt handlers.
  - `port_ltp_to_cap()` converts OPA Port LTP CRC mode bits to capability bits.
  - `get_linkup_link_widths()` initializes active and downgrade link width state after link-up.
  - `apply_link_downgrade_policy()` validates active Tx/Rx downgraded widths against policy and may bounce the link.
- Static APIs in this chunk provide error-string formatting, interrupt source naming, counter read/write accessors, DCC/LCB/8051 handlers, and local state transitions.

## Data Tables and Metadata

- `struct flag_table` maps register bit masks to diagnostic strings and optional consequence flags. It feeds `flag_string()` and the per-register string helpers.
- Error flag tables cover CCE, MISC, PIO, SDMA, send egress status/info, TXE send status, send-context status, RXE, DCC, LCB, DC8051, and DC8051 informational fields. Several aggregate masks, such as `ALL_PIO_FREEZE_ERR`, `ALL_SDMA_FREEZE_ERR`, `ALL_TXE_EGRESS_FREEZE_ERR`, and `ALL_RXE_FREEZE_ERR`, drive freeze recovery decisions.
- `struct err_reg_info` describes second-tier interrupt registers using status, clear, mask, handler, and description fields. `misc_errs[]`, `sdma_eng_err`, `various_err[]`, and `dc_errs[]` bind interrupt source ranges to status registers and handlers.
- `struct cntr_entry` plus `dev_cntrs[]` and `port_cntrs[]` define the counter namespace. Entries identify a display name, CSR offset or software backing, flags such as `CNTR_32BIT`, `CNTR_SYNTH`, `CNTR_VL`, `CNTR_SDMA`, and a callback that performs read/write operations.
- The counter accessor layer supports:
  - Direct 32-bit and 64-bit CSR access for device and port counters.
  - SDMA-engine-indexed counters.
  - LCB counters through `read_lcb_csr()`/`write_lcb_csr()`.
  - Software counters in `hfi1_devdata`, `hfi1_pportdata`, verbs state, and per-CPU counters with zero-baseline tracking.
  - Large sets of error-bit software counters backed by arrays such as `misc_err_status_cnt`, `cce_err_status_cnt`, `rcv_err_status_cnt`, `send_pio_err_status_cnt`, `send_dma_err_status_cnt`, `send_egress_err_status_cnt`, `send_err_status_cnt`, `sw_ctxt_err_status_cnt`, and `sw_send_dma_eng_err_status_cnt`.
- `is_table[]` maps logical interrupt source ranges to name-formatting functions and handling functions for general errors, SDMA engine errors, send-context errors, SDMA interrupts, various interrupts, DC interrupts, receive available/urgent interrupts, send credit interrupts, and reserved ranges.

## Control Flow

- CSR access is centralized through `hfi1_addr_from_offset()`. `read_csr()` returns all ones if the device is not present; `write_csr()` silently skips writes if absent and warns on writes into the receive array address window.
- Counter control flow is table-driven: external readers can select a device or port counter entry, and the entry callback validates VL/SDMA parameters, computes CSR offsets, reads/writes hardware, or reads/writes software state. Per-CPU counters can only be zeroed on write.
- Error interrupt handling is layered:
  - `is_misc_err_int()`, `is_sdma_eng_err_int()`, `is_various_int()`, and `is_dc_int()` decode logical interrupt sources to `err_reg_info` entries.
  - `interrupt_clear_down()` repeatedly reads a second-tier status register, writes the corresponding clear register, calls the handler, and masks repeating bits after `MAX_CLEAR_COUNT`.
  - Per-register handlers log decoded flags, update software counters, and trigger recovery when required.
- Freeze recovery starts when CCE/RXE/PIO/SDMA/egress handlers detect freeze-causing bits. `start_freeze_handling()` optionally self-freezes SPC, marks `HFI1_FROZEN`, notifies SDMA, halts enabled send contexts, signals user space, and queues `freeze_work` unless recovery is aborted. `handle_freeze()` waits for hardware frozen state, runs PIO/SDMA/RXE freeze steps, unfreezes hardware, applies an A0 extra freeze/unfreeze cycle, restores kernel PIO/SDMA/RXE operation, clears `HFI1_FROZEN`, and wakes waiters.
- Send-context error interrupts are special: `is_sendctxt_err_int()` halts the context and leaves clear-down to later restart work. Kernel contexts queue `halt_work`; user contexts must request restart through the driver.
- QSFP interrupts in `handle_qsfp_int()` update cable-cache state, invert module-present interrupt polarity, set offline-disabled reasons, queue link-down work if removal happens while polling, and queue QSFP work when a module is present.
- LCB access is reference-counted under `ppd->hls_lock`. `acquire_lcb_access()` refuses access when the host link state is down, requests host ownership through an 8051 command, sets the selector, and increments `dd->lcb_access_count`. `release_lcb_access()` restores 8051 ownership when the count drops from one to zero and attempts to recover host access if granting back fails.
- DC/LCB lifecycle helpers shut down or restart the 8051/LCB path. `_dc_shutdown()` expects `dd->dc8051_lock`, sets `dd->dc_shutdown`, shuts down LCB with abort semantics, and resets the 8051. `_dc_start()` reverses this, waits for firmware readiness, restores reset and LCB error-enable state, and clears `dd->dc_shutdown`.
- `handle_verify_cap()` is the main link capability negotiation worker. It enters verify-cap state, shuts down LCB, applies FPGA-serdes adjustments, reads remote PHY/fabric/link/device fields from 8051-backed state, chooses vAU/VL15/CRC mode/link speed, configures sideband credit for 14B CRC when enabled, caches Port LTP CRC fields, assigns remote credit-return AU tables, applies A0 link-kill workarounds, resets LCB FIFOs, masks LCB errors, gives 8051 LCB access, and moves to `HLS_GOING_UP`.
- Link-up handling sets `HLS_UP_INIT`, caches round-trip LTP count, clears link-up counters, resets link defaults, programs cached VL15 credits except in quick-linkup/simulator paths, and bounces if active speed violates enabled policy.
- Link-down handling moves offline before 8051 access, reads/downconverts local and neighbor reasons when the link had been up, records SMA-visible reason fields, resets neighbor cache, disables receive port, and either powers down DC for missing QSFP modules or restarts link bring-up.
- Link downgrade handling refreshes active lane widths through 8051 registers, applies policy under `hls_lock`, bounces on disabled/out-of-policy downgrade, and updates transmit wait counters on accepted downgrades.
- `handle_8051_interrupt()` decodes firmware-set information and host-message bits. It queues SMA, link-up, verify-cap, link-down, and link-downgrade work; services external-device requests; counts unknown frames; suppresses duplicate link-down queueing via `is_link_down_queued`; and masks the lost-heartbeat interrupt after first report.
- `handle_dcc_err()` records first uncorrectable/fmconfig/rcvport error info for later management queries, logs decoded reason text, increments link-down count for link errors, honors `port_error_action` bounce masks, suppresses selected fault-injection noise, and queues link bounce when configured.
- Receive available and urgent interrupts both resolve a receive context by index, call `handle_user_interrupt()`, and put the context reference; out-of-range or missing contexts log errors.
- SDMA grouped interrupts identify interrupt type and engine from `source / TXE_NUM_SDMA_ENGINES` and `source % TXE_NUM_SDMA_ENGINES`, then call `sdma_engine_interrupt()` if valid.

## State and Synchronization

- Device state touched directly includes `dd->flags`, BAR bases, revision fields, `dd->per_sdma`, send context arrays, receive context counts, link/DC state fields, LCB access count, cached VL15 buffer credits, error-info fields, counter arrays, software counters, and the freeze event queue.
- Port state touched includes host link state, link speed/width active and policy fields, QSFP cache flags, offline-disabled reason, link-down reason fields, P_Key slots, unknown-frame count, port transmit discard counters, and workqueue items.
- Locking and concurrency:
  - `ppd->hls_lock` serializes LCB ownership transitions and link-state-sensitive downgrade policy.
  - `dd->dc8051_lock` serializes DC shutdown/start.
  - `dd->rcvctrl_lock` protects read-modify-write updates to `RCV_CTRL`.
  - `ppd->qsfp_info.qsfp_lock` protects QSFP cache and interrupt flags.
  - `dd->sc_lock` protects send context lookup and halt transition in send-context error handling.
  - RCU protects reads of `dd->sdma_map` in `engine_to_vl()`.
  - Workqueues move long-running link/freeze/QSFP tasks out of interrupt context.
  - `xchg(&ppd->is_link_down_queued, ...)` coalesces link-down work.
- Timers: `init_rcverr()` initializes `dd->rcverr_timer`, and `update_rcverr_timer()` periodically checks receive overflow counters for configured PortErrorAction link bounce.

## Dependencies

- Linux kernel facilities: PCI/MMIO `readq`/`writeq`, timers, workqueues, mutexes/spinlocks, RCU, per-CPU counters, bit helpers, module parameters, and delay/sleep APIs.
- HFI1-local headers provide register offsets/masks, link-state constants, data structures, work items, and helper APIs through `hfi.h`, `trace.h`, `mad.h`, `pio.h`, `sdma.h`, `eprom.h`, `efivar.h`, `platform.h`, `aspm.h`, `affinity.h`, `debugfs.h`, `fault.h`, and `netdev.h`.
- Hardware-facing dependencies visible in this chunk include CCE, RXE, TXE PIO/SDMA/egress, DCC, LCB, DC8051, QSFP, receive-context, send-context, and counter CSRs.
- Cross-module calls include PIO freeze/unfreeze and credit helpers, SDMA interrupt/freeze/error helpers, receive-context get/put/control helpers, user interrupt dispatch, QSFP presence/work helpers, link-state setters/starters, 8051 command helpers, LCB CSR helpers, management/event helpers, and verbs/debug/fault helpers.

## Risks and Edge Cases

- `interrupt_clear_down()` masks bits after repeated clear attempts. This prevents interrupt storms but can hide persistent hardware failures until external diagnostics inspect masks/logs.
- Several error-info fields store only the first event while the status bit is clear; later hardware errors may be logged but not captured for management state until another component clears those fields.
- Egress error attribution is approximate by design because `SEND_EGRESS_ERR_INFO` is one shared bitfield. Multiple packets, repeated same-bit errors, or errors across VLs can be collapsed or attributed to the triggering VL.
- `acquire_lcb_access()` spins with `udelay(1)` when `sleep_ok` is false. Non-sleeping callers can busy-wait behind `hls_lock`.
- `rxe_freeze()` assumes `hfi1_rcd_get_by_index()` returns a usable context before passing it to `hfi1_rcvctrl()`; this chunk does not show whether all indices are guaranteed populated during freeze.
- Link-up handling enforces speed policy after announcing `HLS_UP_INIT`, then bounces. Consumers observing the transient up-init state may need to tolerate immediate down/restart.
- `apply_link_downgrade_policy()` waits up to roughly 1000 short sleeps for `HLS_GOING_UP` to resolve while holding and releasing `hls_lock`; behavior under slow firmware link-up is timeout-and-ignore unless policy later triggers a bounce.
- `handle_8051_interrupt()` treats many firmware info bits as informational. Unknown or unexpected host messages are logged but do not force recovery unless they map to known link-down/LNI paths.
- Lost 8051 heartbeat interrupt is disabled after first report to stop repeated interrupts, so recovery must depend on other paths or operator intervention.
- Many hardware workarounds are revision or emulator specific. Incorrect `dd->icode`, `dd->irev`, `dd->dc8051_ver`, or revision fields could select unsafe link/LCB behavior.
- `write_csr()` protects only one receive-array address window by `WARN_ON`; other invalid offsets depend on caller discipline and register definitions.

## Unresolved Cross-Chunk References

- The chunk forward-declares or calls many functions whose definitions are outside lines 1-8252, including `encoded_size()`, `chip_to_opa_lstate()`, `set_physical_link_state()`, `read_vc_remote_phy()`, `read_vc_remote_fabric()`, `read_vc_remote_link_width()`, `read_vc_local_link_mode()`, `read_remote_device_id()`, `read_local_lni()`, `read_tx_settings()`, `set_partition_keys()`, `link_state_name()`, `link_state_reason_name()`, `do_8051_command()`, `read_idle_sma()`, `thermal_init()`, wait-for-link helpers, `read_planned_down_reason_code()`, `read_link_down_reason()`, `handle_temp_err()`, `qos_rmt_entries()`, `wait_link_transfer_active()`, `clear_rsm_rule()`, and likely the generic interrupt dispatcher after `is_table[]`.
- Counter read/write API entry points that consume `dev_cntrs[]` and `port_cntrs[]`, plus any debugfs/sysfs exposure of counter names and flags, are outside this chunk.
- The actual definitions of `read_lcb_csr()`, `write_lcb_csr()`, `wait_fm_ready()`, `assign_remote_cm_au_table()`, `read_ltp_rtt()`, `clear_linkup_counters()`, `active_egress_rate()`, `get_xmit_wait_counters()`, and `set_link_down_reason()` are not in this chunk, so exact hardware sequencing and error propagation need later chunks.
- The chunk ends before the top-level interrupt routine that presumably walks `is_table[]`, so source-bit decoding, interrupt acknowledgement order, threading model, and masking semantics remain unresolved.
- Initialization and teardown callers for `init_rcverr()`, `free_rcverr()`, `init_lcb_access()`, workqueue setup, interrupt setup, and module/device lifecycle are outside this range.


### chunk_c0f6bf4ec98b_0002 lines 8253-15444

# Chunk Research: chunk_c0f6bf4ec98b_0002

Source path: `sources/linux/drivers/infiniband/hw/hfi1/chip.c`
Line range: 8253-15444

## Scope

This chunk is the central and final large slice of the HFI1 chip implementation. It covers interrupt dispatch, receive-context interrupt completion, 8051 firmware commands, LCB CSR access, link bring-up and link-state transitions, QSFP handling, receive-array/TID programming, fabric-manager tables, VL buffer-credit programming, receive context control, device and port counters, interrupt setup, chip reset/init sequencing, RSM/QoS/FECN/netdev receive mapping, per-context J_KEY/P_KEY checks, cleanup, ASIC peer sharing, PBC creation, and thermal shutdown handling.

The chunk starts inside the interrupt-source dispatch region and ends at the end of `handle_temp_err()`. Some interrupt tables and many callbacks invoked by this code are defined outside the range.

## APIs And Data

- Interrupt entry points: `general_interrupt()`, `sdma_interrupt()`, `receive_context_interrupt_napi()`, `receive_context_interrupt()`, and `receive_context_thread()` are IRQ handlers. `force_recv_intr()` can force a receive interrupt.
- Link and 8051 APIs: `read_physical_state()`, `read_logical_state()`, `read_lcb_csr()`, `write_lcb_csr()`, `load_8051_config()`, `read_8051_config()`, `write_host_interface_version()`, `read_misc_status()`, `hfi1_read_link_quality()`, `send_idle_sma()`, `start_link()`, `reset_qsfp()`, `qsfp_event()`, `init_qsfp_int()`, `bringup_serdes()`, `hfi1_quiet_serdes()`, `set_link_state()`, `driver_pstate()`, `driver_lstate()`, and `set_link_down_reason()`.
- Port configuration APIs: `hfi1_get_ib_cfg()`, `hfi1_set_ib_cfg()`, `fm_get_table()`, `fm_set_table()`, `set_buffer_control()`, `open_fill_data_vls()`, `stop_drain_data_vls()`, `assign_remote_cm_au_table()`, `create_pbc()`, and `opa_pstate_name()`.
- Receive APIs: `hfi1_put_tid()`, `hfi1_clear_tids()`, `lrh_max_header_bytes()`, `ns_to_cclock()`, `cclock_to_ns()`, `update_usrhead()`, `hdrqempty()`, `hfi1_validate_rcvhdrcnt()`, `set_hdrq_regs()`, and `hfi1_rcvctrl()`.
- Counter APIs: `hfi1_read_cntrs()`, `hfi1_read_portcntrs()`, `read_dev_cntr()`, `write_dev_cntr()`, `read_port_cntr()`, and `write_port_cntr()`.
- Init/cleanup APIs: `set_intr_bits()`, `remap_intr()`, `remap_sdma_interrupts()`, `reset_interrupts()`, `hfi1_init_ctxt()`, `hfi1_tempsense_rd()`, `hfi1_init_aip_rsm()`, `hfi1_deinit_aip_rsm()`, `hfi1_set_ctxt_jkey()`, `hfi1_clear_ctxt_jkey()`, `hfi1_set_ctxt_pkey()`, `hfi1_clear_ctxt_pkey()`, `hfi1_start_cleanup()`, and `hfi1_init_dd()`.
- Chunk-local data includes the small `lcb_cache[]`, `ib_cfg_name_strings[]`, link-state diagnostic string tables, VL arbitration cache helpers, `struct rsm_map_table`, `struct rsm_rule_data`, and thermal sensor constants.

## Control Flow

Interrupt flow starts with `general_interrupt()` reading masked CCE interrupt status registers, clearing set bits, then walking set bits through `is_interrupt()` and the external `is_table`. SDMA has its own vector path through `sdma_interrupt()`, which reads only the engine mask and calls `sdma_engine_interrupt()`. Receive interrupts share `receive_interrupt_common()`, then either schedule NAPI, process packets directly, or wake the threaded handler; all receive paths end by clearing the receive interrupt and forcing a new one if a packet arrived after the clear.

8051 command flow is serialized by `dd->dc8051_lock` in `do_8051_command()`. It refuses commands during DC shutdown, attempts one DC restart after a previous timeout, writes host-command CSRs in a two-step request-new sequence, polls for completion, extracts return data and return code, and clears the command register for the next caller.

Link flow centers on `set_link_state()`, guarded by `ppd->hls_lock`. It validates expected host-link-state transitions, drives physical state changes through the 8051, polls physical/logical state CSRs, updates `ppd->host_link_state`, updates userspace status flags, enables/disables RX, starts SDMA on active, and dispatches an IB port-active event after dropping the mutex. `goto_offline()` is the major helper for safe offline transitions, including LCB cache update, physical offline request, optional QSFP transmitter disable, LCB host access restore, logical-down verification, cooldown wait, link-up-change notification, and active-width reset.

Initialization flow in `hfi1_init_dd()` is staged: initialize per-port defaults, map PCIe, save PCI state, identify implementation, derive link/timeout parameters, read GUIDs, initialize shared ASIC data, reset/init chip CSRs, initialize EPROM/platform/firmware, perform optional PCIe Gen3 transition, initialize early chip state, allocate AIP RX data, size contexts, initialize RXE/TXE/other blocks, initialize affinity, send contexts, kernel contexts, ASPM, per-VL send contexts, SDMA, interrupts, completion vectors, LCB access, firmware load, thermal sensor, counters, receive error handling, and user refcount. Error paths unwind through labels that clean counters, receive errors, interrupts, RX data, PCIe state, and devdata.

## State And Data Effects

- Hardware CSRs are the dominant state target. The code writes CCE interrupt masks/maps/clears, DC/8051 command registers, LCB registers, DCC link config, QSFP ASIC GPIO/mask/invert registers, SEND/RCV/TXE/RXE CSRs, RSM rules and map tables, credit-merge tables, send-context checks, receive-context controls, and thermal polling registers.
- `struct hfi1_devdata` state updated here includes `gi_mask[]`, 8051 timeout/shutdown fields, context counts, RcvArray allocation geometry, send-context counts, counter buffers/name tables, synthetic-counter baselines, ASIC peer data, `icode`/revision/HFI id, receive interrupt timeout CSR value, board/serial/OUI strings, AIP RSM user count, and flags such as `HFI1_FORCED_FREEZE`.
- `struct hfi1_pportdata` state updated here includes link width/speed supported/enabled/active fields, VL counts, MTUs, CRC modes, thresholds, host link state, link enabled/ready flags, link-down reasons, QSFP retry/interrupt/cache state, VL arbitration caches, status page bits, `actual_vls_operational`, QoS shift, and current egress rate.
- Receive context state updated here includes header/eager/expected queue CSR bases and sizes, sequence counters, cached head values, receive timeout tuning, eager/expected TID array contents, NAPI scheduling, and tail-update address safety.
- Counter state uses allocated kernel buffers and per-CPU counters, plus synthetic shadow arrays to detect wrap/saturation for 32-bit and synthetic counters.

## Dependencies

- Register access depends on `read_csr()`, `write_csr()`, `read_kctxt_csr()`, `write_kctxt_csr()`, `read_uctxt_csr()`, `write_uctxt_csr()`, `writeq()`, `flush_wc()`, and the large CSR/mask macro set visible in surrounding headers/generated files.
- Interrupt dispatch depends on external interrupt-source definitions and handlers, especially `is_table`, `is_int` callbacks, MSI-X setup/cleanup helpers, SDMA interrupt helpers, and receive-context IRQ allocation in `msix.c`.
- Link management depends on external DC/LCB/firmware helpers such as `_dc_shutdown()`, `_dc_start()`, `dc_start()`, `dc_shutdown()`, `wait_fm_ready()`, `set_8051_lcb_access()`, `set_host_lcb_access()`, `acquire_lcb_access()`, `release_lcb_access()`, `fabric_serdes_reset()`, `tune_serdes()`, `load_firmware()`, and `hfi1_firmware_init()`.
- QSFP paths depend on module-presence/I2C helpers: `qsfp_mod_present()`, `one_qsfp_read()`, `set_qsfp_tx()`, `get_port_type()`, `acquire_chip_resource()`, `release_chip_resource()`, `qsfp_resource()`, and `set_up_i2c()`.
- Receive, send, and mapping paths depend on SDMA/PIO/context helpers including `sdma_map_init()`, `pio_map_init()`, `pio_send_control()`, `sc_wait()`, `sdma_wait()`, `pause_for_credit_return()`, `pio_select_send_context_vl()`, `sc_set_cr_threshold()`, `init_sc_pools_and_sizes()`, `init_send_contexts()`, `hfi1_create_kctxts()`, `init_pervl_scs()`, and netdev RMT helpers.
- Fabric-manager and MAD consumers call these APIs from `mad.c`, while open/close/user/netdev/init paths call `hfi1_rcvctrl()` and link setup APIs from other files in the same driver.

## Risks And Invariants

- `set_link_state()` must not be called from interrupt context because several branches sleep or poll for seconds. The function serializes with `ppd->hls_lock`; callers must tolerate long latency and strict transition validation.
- Receive interrupt EOI is race-sensitive: the code clears the receive interrupt, checks memory and then the hardware tail CSR, and forces a new interrupt if packets are present. Removing the local IRQ protection or the CSR fallback can lose receive wakeups.
- `do_8051_command()` is a central firmware command bottleneck. Timeout handling intentionally escalates from one DC restart to permanent command refusal; changing that policy can hide a stuck 8051 or cause repeated disruptive resets.
- LCB CSR access changes depending on host link state. During `HLS_UP` it goes through 8051, during transitional states only cached counters are available, and otherwise the host reads/writes directly. New callers must understand that `-EBUSY` can be a state artifact, not just an I/O failure.
- VL credit changes in `set_buffer_control()` follow a hardware-mandated ordering. The global/shared/dedicated limit lowering and status-clear waits are there to avoid credit loss; timeout handling logs and continues, explicitly leaving link-bounce recovery as a possible requirement.
- VL arbitration weight changes drain data VLs on non-A0 hardware while link is up. Failure to reopen VLs after successful drain would stall traffic; changing weights while FIFOs hold packets can strand packets on zero-weight VLs.
- `hfi1_rcvctrl()` encodes several hardware workarounds and ordering constraints: header queue memory is zeroed before enable, timeout/count are written after enable, dummy tail addresses are restored on disable, and the sticky `BlockedRHQFull` status workaround uses specific head writes.
- Init error unwinding is label-based and asymmetric in places, especially around firmware load/dispose, EPROM/platform state, counters, receive errors, MSI-X, and RX allocation. Adding resources in `hfi1_init_dd()` requires adding cleanup at the right label.
- `init_asic_data()` shares `asic_data` between peer HFIs under `hfi1_dev_table`; lifetime and peer discovery depend on GUID-derived identity and `hfi1_id`.
- Thermal critical handling bypasses the normal graceful link-state machinery for speed. It sets forced freeze, starts freeze handling, directly requests offline through 8051, and shuts down DC.

## Unresolved Cross-Chunk References

- The interrupt-source table and many interrupt handlers called by `is_interrupt()` are outside this chunk, so exact source-to-handler mapping is unresolved here.
- Several link-event paths that call `set_link_state()` are in earlier parts of `chip.c` and other files; this chunk shows the state machine implementation but not every event source.
- Counter table definitions `dev_cntrs[]`, `port_cntrs[]`, counter callback implementations, and many CSR constants are outside the range.
- Module parameters and globals such as `loopback`, `quick_linkup`, `num_vls`, `krcvqs`, `rcv_intr_count`, `rcv_intr_timeout`, `hfi1_cu`, `link_crc_mask`, `use_flr`, and capability macros are referenced but not defined in this chunk.
- `handle_temp_err()` is visible, but the interrupt/error path that calls it is outside the range.
- Cleanup after `hfi1_start_cleanup()` and final device removal sequencing are outside this chunk; this function is explicitly only the first cleanup stage.

