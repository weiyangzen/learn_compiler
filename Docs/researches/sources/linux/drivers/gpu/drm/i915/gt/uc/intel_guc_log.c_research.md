# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_log.c

## Purpose
`intel_guc_log.c` manages the shared GuC firmware log buffer, log level control, relayfs streaming, overflow accounting, and debug dumping. It also provides buffer sizing and offset helpers used by the capture subsystem.

## Important APIs/Data Structures
Public APIs include `intel_guc_log_init_early()`, `intel_guc_log_create()`, `intel_guc_log_destroy()`, `intel_guc_log_set_level()`, `intel_guc_log_relay_open()`, `intel_guc_log_relay_start()`, `intel_guc_log_relay_flush()`, `intel_guc_log_relay_close()`, `intel_guc_log_handle_flush_event()`, `intel_guc_log_info()`, `intel_guc_log_dump()`, `intel_guc_check_log_buf_overflow()`, `intel_guc_get_log_buffer_size()`, `intel_guc_get_log_buffer_offset()`, and `intel_guc_log_section_size_capture()`.

Key data structures are `struct intel_guc_log`, per-section size settings, `struct guc_log_buffer_state`, relay channel callbacks, and per-buffer stats. Sections are debug, crash dump, and capture, with defaults varying by debug config.

## Control Flow
Creation computes GuC-compatible section units/counts, allocates a combined GuC log VMA, maps it WC, and initializes the default log level from module parameters/config. Log-level changes send `INTEL_GUC_ACTION_UK_LOG_ENABLE_LOGGING` under runtime PM and `guc_lock`.

When relay is opened, a relay channel is created under GuC debugfs and the log object is referenced. Start queues an initial copy. Flush events queue high-priority work; the worker snapshots debug/crash state, checks overflow counters, updates shared read pointers and flush flags, copies new log bytes into the relay subbuffer, advances relay state, and sends a flush-complete action. Forced flush asks GuC to flush then copies again. Dumping maps the log object and prints dwords through a `drm_printer`.

## Dependencies
The file depends on debugfs/relayfs, runtime PM, i915 WC memcpy, GuC send helpers, GuC FWIF log layouts, GuC capture size integration, IRQ synchronization, and DRM managed mutex initialization.

## Integration Points
GuC CT dispatch calls `intel_guc_log_handle_flush_event()` on log flush notifications. Debugfs calls log dump, level, and relay APIs. Capture uses this file for capture section size/offset and overflow tracking. GuC init params consume log size/unit fields through ADS/control setup outside this file.

## Risks
Relay mode uses no-overwrite subbuffers, so slow consumers increase `relay.full_count` and can drop new relay data. WC memory reads require `i915_memcpy_from_wc()` availability for relay open. Host/GuC coordination depends on correctly updating `read_ptr`, `flush_to_file`, and sending flush-complete. Size unit/count conversion must fit GuC bitfields, and crash/debug sections must use matching allocation units.

## Test/Build Signals
Build coverage checks relay/debugfs APIs and GuC ABI constants. Runtime signals include debugfs `guc_log_dump`, `guc_load_err_log_dump`, `guc_log_level`, `guc_log_relay`, GuC log stats, overflow notices, relay full counts, and errors from log control/flush actions.
