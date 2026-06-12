# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_scb.c

## Purpose

`aic94xx_scb.c` handles non-I/O SCB completion paths for the AIC94xx driver, especially empty-buffer event SCBs and CONTROL_PHY commands. It translates firmware link/PHY events into libsas notifications, manages port formation for wide ports, reposts empty data buffers, and exposes PHY control operations.

Despite the filename, this file is not the generic SCB allocator. It is mainly the event/control SCB layer.

## Important APIs and Data Structures

Important public functions are `asd_invalidate_edb`, `asd_init_post_escbs`, `asd_build_control_phy`, `asd_ascb_timedout`, and `asd_control_phy`.

Key internal handlers include `asd_phy_event_tasklet`, `asd_bytes_dmaed_tasklet`, `asd_link_reset_err_tasklet`, `asd_primitive_rcvd_tasklet`, `escb_tasklet_complete`, and `control_phy_tasklet_complete`. Port bookkeeping is handled by `asd_form_port`, `asd_deform_port`, `asd_get_attached_sas_addr`, and `ord_phy`.

Important data structures come from other headers: `struct asd_ascb`, `struct done_list_struct`, `struct empty_scb`, `struct control_phy`, `struct asd_phy`, `struct asd_port`, and libsas `struct asd_sas_phy`/`sas_phy` state.

## Control Flow

Empty SCBs are posted by `asd_init_post_escbs`, which installs `escb_tasklet_complete` as the completion callback for each ESCB. When firmware DMA-completes an empty buffer, the done-list opcode identifies an EDB slot and `status_block[0]` identifies the event type.

`escb_tasklet_complete` first handles special firmware requests such as `REQ_TASK_ABORT` and `REQ_DEVICE_RESET`, walking the pending queue and calling `sas_task_abort` where needed. It then dispatches normal events: BYTES_DMAED copies the received frame, derives the attached SAS address, forms or updates a port, and notifies `PORTE_BYTES_DMAED`; PRIMITIVE_RECVD reports broadcast or hard reset events; PHY_EVENT reports OOB, spinup hold, loss of signal, or OOB errors; LINK_RESET_ERROR disconnects/deforms the port and may post an ENABLE_PHY control SCB; TIMER_EVENT reports link loss.

After each event, `asd_invalidate_edb` clears the buffer, marks it invalid, and reposts the ESCB when all seven EDBs in that SCB have been consumed.

PHY control enters through `asd_control_phy`, optionally updates requested link rates, allocates an ASCB, builds a `CONTROL_PHY` SCB with `asd_build_control_phy`, posts it, and relies on `control_phy_tasklet_complete` to update enabled PHY masks, LED state, OOB/link state, and free the ASCB.

## Dependencies

This file depends on `aic94xx.h`, `aic94xx_reg.h`, `aic94xx_hwi.h`, `aic94xx_seq.h`, and `aic94xx_dump.h`. It uses register/bit definitions for OOB status, primitive status, speed masks, and PHY control fields. It also uses ASCB posting/allocation helpers, LED helpers, DDB updates via `asd_update_port_links`, and libsas notification APIs.

Kernel dependencies include spinlocks, GFP allocation modes, timers, and SCSI host headers.

## Integration Points

The file integrates firmware event delivery with the libsas transport class through `sas_notify_phy_event`, `sas_notify_port_event`, `sas_phy_disconnected`, and `sas_task_abort`.

It integrates with sequencer setup through `asd_update_port_links`, which updates DDB 0 port mapping after port formation. It integrates with error handling by marking tasks for reset or aborting pending tasks when firmware emits special EDB requests.

`asd_control_phy` is the low-level driver implementation behind libsas PHY operations such as link reset, hard reset, disable, spinup release, and link-rate changes.

## Risks

The code runs in tasklet/IRQ context for completions, so allocation uses `GFP_ATOMIC` in retry paths and locking must be correct around pending queues, frame buffers, and port maps.

EDB indexing is encoded in done-list opcodes and status blocks. Bad indexes or stale ESCBs can corrupt event buffers or fail to repost them, causing link events to stop.

Port formation relies on matching local and attached SAS addresses. SATA devices synthesize attached SAS addresses from adapter profile data and ordered PHY index, so incorrect profile data can create wrong port identity.

The special `REQ_TASK_ABORT` and `REQ_DEVICE_RESET` paths walk the pending queue and call `sas_task_abort`; races with normal completion or upper-layer error handling are possible if task state changes concurrently.

## Test and Build Signals

Build signals include successful resolution of OOB/primitive constants, libsas notification symbols, and ASCB/EDB helper prototypes.

Runtime signals include successful ESCB posting during initialization, hotplug detection, received identify/FIS frame capture, wide-port formation, broadcast change notifications, hard reset handling, PHY disable/enable/link reset operations, and EDB reposting after all buffers are consumed. Error-path validation should force link reset errors, OOB errors, and firmware-requested task abort/device reset events.
