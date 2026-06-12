# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_capture.c

## Purpose
`intel_guc_capture.c` builds and consumes GuC error-state capture data for i915. It supplies GuC with platform-specific MMIO register capture lists through ADS, parses GuC-produced capture records from the capture section of the GuC log buffer, stores parsed nodes for later coredump matching, and prints matched capture data into i915 error reports.

## Important APIs/Data Structures
The public entry points are `intel_guc_capture_init()`, `intel_guc_capture_destroy()`, `intel_guc_capture_getlistsize()`, `intel_guc_capture_getlist()`, `intel_guc_capture_getnullheader()`, `intel_guc_capture_process()`, `intel_guc_capture_is_matching_engine()`, `intel_guc_capture_get_matching_node()`, `intel_guc_capture_free_node()`, and `intel_guc_capture_print_engine_node()`.

Important internal structures include device register-list descriptor arrays (`gen8_lists`, `xe_lp_lists`), optional steered register extension lists (`guc->capture->extlists`), ADS cache records (`ads_cache`), parsed output nodes (`struct __guc_capture_parsed_output`), and capture ring state (`struct __guc_capture_bufstate`). GuC-facing layouts come from `guc_capture_fwif.h` and `intel_guc_fwif.h`, especially `struct guc_mmio_reg`, `struct guc_debug_capture_list`, `struct guc_state_capture_group_header_t`, and `struct guc_state_capture_header_t`.

## Control Flow
Initialization allocates `guc->capture`, selects Gen8 or Xe LP register-list tables, allocates steered render-class extension registers when needed, initializes output/cache lists, and checks the configured capture buffer size. ADS later calls `intel_guc_capture_getlistsize()` and `intel_guc_capture_getlist()` to obtain cached GuC register-list blobs per owner/list type/class.

At runtime, a GuC state-capture notification eventually calls `intel_guc_capture_process()`. The implementation snapshots the capture log-buffer state, validates read/write offsets, extracts group headers, data headers, and MMIO register entries from a byte-stream ring buffer, then builds parsed output nodes. The parser can split dependent engine captures into separate nodes by cloning global/class register lists. Later coredump capture calls match nodes by GuC engine class/instance, GuC context id, and LRCA, detach a node from `outlist`, and attach it to `intel_engine_coredump`.

## Dependencies
This file depends on i915 GT engine register definitions, GuC FW interface definitions, GuC capture FW layouts, GuC logging helpers, coredump structures, write-combining memory helpers, interrupt/runtime reset state, and MCR steering iteration. It also depends on `intel_guc_log.c` for capture buffer sizing, overflow accounting, and log-buffer offsets.

## Integration Points
ADS consumes generated capture lists when programming GuC. The CT request path invokes the capture notification handler through GuC-to-host messages. `i915_gpu_error` and engine coredump code use matching/printing/free helpers to include GuC register captures in user-visible error state. The log subsystem provides the shared buffer that holds GuC capture output.

## Risks
The parser must handle ring wrap without padding, misaligned data, partial captures, unknown capture types, and overflow counters. Preallocated parsed nodes can be exhausted, causing reuse of the oldest unclaimed output node. Missing register-list definitions return `-ENODATA`, which is expected for intentionally empty class lists but risky if a platform table is incomplete. Matching depends on LRCA, GuC id, and engine class/instance staying consistent with GuC notifications.

## Test/Build Signals
Build coverage should catch missing register macros, FWIF layout mismatches, and conditional `CONFIG_DRM_I915_CAPTURE_ERROR` print code. Runtime signals include GuC warnings for short/missing lists, capture buffer size warnings, overflow notices from `intel_guc_check_log_buf_overflow()`, and coredump messages such as "No register capture node found" or "No matching ee-node".
