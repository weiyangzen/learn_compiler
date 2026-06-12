# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_ct.c

## Purpose
`intel_guc_ct.c` implements GuC Command Transport Buffer communication. It allocates shared H2G and G2H buffers, registers them with GuC, sends HXG requests with fences, waits for synchronous responses, handles nonblocking sends, drains incoming GuC messages, and dispatches GuC events to subsystem handlers.

## Important APIs/Data Structures
Public functions are `intel_guc_ct_max_queue_time_jiffies()`, `intel_guc_ct_init_early()`, `intel_guc_ct_init()`, `intel_guc_ct_fini()`, `intel_guc_ct_enable()`, `intel_guc_ct_disable()`, `intel_guc_ct_send()`, `intel_guc_ct_event_handler()`, and `intel_guc_ct_print_info()`.

The main state is `struct intel_guc_ct`, with send/receive `struct intel_guc_ct_buffer`, tasklet-backed receive processing, pending response requests, queued incoming event requests, wait queue, stall timestamp, and debug dead-CT state. Internal request records (`struct ct_request`) track fences, status, and optional response payload buffers. Incoming messages use flexible-array `struct ct_incoming_msg`.

## Control Flow
Early init sets locks, lists, wait queue, tasklet, and workers. Init allocates one GGTT-mapped blob containing send/receive descriptors and buffers. Enable resets descriptors, registers G2H then H2G buffer addresses/sizes through GuC self config, then enables CTB through an MMIO control action.

`intel_guc_ct_send()` rejects disabled or broken CT, chooses nonblocking or blocking send, and writes CT/HXG headers plus payload into the H2G ring. Blocking sends add a pending `ct_request`, reserve expected G2H space, notify GuC, wait for a matching response fence, handle retry responses, copy payload if present, release credits, and unlink the request. G2H interrupts call `intel_guc_ct_event_handler()`, which drains one or more messages through a tasklet. Responses complete pending requests; events are either handled immediately for TLB invalidation or queued to a workqueue that dispatches action-specific handlers.

## Dependencies
This file depends on GuC CTB/HXG ABI macros from `intel_guc_fwif.h`, GuC MMIO/self-config/send/notify helpers, kernel circular-buffer macros, tasklets, workqueues, spinlocks, atomics, wait helpers, and i915 GuC subsystems such as submission, logging, error capture, crash handling, and TLB invalidation.

## Integration Points
CT is the primary transport behind most `intel_guc_send()` traffic after firmware boot. Incoming actions dispatch to `intel_guc_to_host_process_recv_msg()`, deregistration and scheduling completion handlers, context reset and engine failure processing, `intel_guc_error_capture_process_msg()`, log flush handling, crash processing, and TLB invalidation completion.

## Risks
Correctness depends on ring head/tail accounting, atomic space tracking, G2H credit reservation, write barriers before descriptor tail updates, and matching response fences. Descriptor corruption marks buffers broken and can make CT return `-EPIPE`. Stalls use a 1500 ms deadlock threshold and can trigger debug capture. Nonblocking sends must declare expected response size using flags or unexpected G2H pressure can occur. A receive-side corruption or unsupported message type can drop messages and mark CT dead in debug builds.

## Test/Build Signals
Build coverage validates ABI macros and action handler prototypes. Runtime signals include CT debugfs `guc_info` output, CT error logs for unsolicited responses, no-response timeouts, corrupt descriptors, stalled communication, and debug dead-CT reports. Selftests may exercise unsolicited fast responses through `fast_response_selftest`.
