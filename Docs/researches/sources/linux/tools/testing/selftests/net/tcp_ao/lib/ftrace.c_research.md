# Research: sources/linux/tools/testing/selftests/net/tcp_ao/lib/ftrace.c

## Purpose

`lib/ftrace.c` provides the generic tracefs/ftrace runner for TCP-AO selftests. It mounts tracefs, creates per-test tracing instances, disables noisy options, starts a reader thread on `trace_pipe`, and tears tracing down through the test destructor mechanism.

## Important APIs and Data Structures

Public APIs are `tracer_get_savedlines_nr`, `tracer_get_savedlines`, `setup_trace_event`, `create_ftracer`, `destroy_ftracer`, `test_setup_tracing`, and `test_init_ftrace`. Internal helpers include `mount_ftrace`, `unmount_ftrace`, `disable_trace_options`, `setup_buffer_size`, `setup_ftrace_instance`, `setup_trace_thread`, `stop_trace_thread`, `final_wait_for_events`, `destroy_all_ftracers`, and `get_ns_cookie`.

The main data structure is `struct test_ftracer`, which stores the reader thread, instance path, trace pipe FILE, callbacks for line processing/destruction/expectation state, saved trace lines, condition variable, mutex, and linked-list pointer.

## Control Flow

`test_init_ftrace` records netns cookies for both test namespaces and primes the ftrace capability check. `test_setup_tracing` mounts tracefs once, registers cleanup, and calls the TCP-AO-specific tracer setup. `create_ftracer` creates a tracefs instance, configures options and buffer size, allocates the saved-line buffer, initializes synchronization primitives, and starts a reader thread. Teardown waits briefly for expected events, cancels the reader, removes the instance, calls the tracer destructor, frees saved lines, and unmounts tracefs at process cleanup.

## Dependencies

The file depends on tracefs mount support, pthreads, condition variables, `test_echo`, namespace switching helpers, `SO_NETNS_COOKIE`, and callback definitions from `aolib.h`. It requires enough privilege to mount tracefs and create tracing instances.

## Integration Points

This is the generic tracing substrate used by `ftrace-tcp.c`. It integrates with kselftest cleanup through `test_add_destructor`, with netns setup through namespace cookies, and with individual test expectations through tracer callbacks.

## Risks

Mounting tracefs and canceling a blocking reader thread are privilege- and environment-sensitive. The code intentionally buffers only a limited number of unexpected lines; excessive trace noise can overflow the buffer and hide later events. Cleanup errors can affect later tests if tracefs instances or mounts remain.

## Test and Build Signals

Build success requires pthread and tracefs-related libc headers. Runtime signals include successful tracefs mount, valid distinct netns cookies, no tracer thread errors, and teardown messages from the TCP-AO-specific tracer showing matched or skipped trace checks.
