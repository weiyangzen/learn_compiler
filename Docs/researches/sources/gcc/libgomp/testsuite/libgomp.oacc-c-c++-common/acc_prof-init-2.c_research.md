# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/acc_prof-init-2.c

## Purpose
This OpenACC testcase exercises OpenACC profiling callback registration and event payload validation. It uses small kernels or API calls to pin down runtime diagnostics, callback payloads, ABI details, or async behavior that could regress independently of larger applications.

## Important APIs/Data Structures
Primary entry points or helpers are `acc_register_library`, `cb_device_init_start`, `cb_device_init_end`, `main`. Important runtime/library calls include `acc_register_library`, `assert`, `acc_get_device_type`, `acc_init`, `acc_shutdown`. The profiling tests also treat callback signatures from `acc_prof.h` as an API contract: `acc_prof_info`, `acc_event_info`, `acc_api_info`, and the registration hooks must all match the expected layout and valid-byte/version fields.

## Control Flow
The control flow is state-machine driven. A custom `acc_register_library` stores callback hooks, `main` registers handlers for specific profiling events, launches one or more OpenACC constructs, and each callback asserts the current state before advancing it. The regression therefore validates both event ordering and the metadata delivered for each event class.

## Dependencies
Direct source dependencies are `<assert.h>`, `<stdbool.h>`, `<acc_prof.h>`. It depends on OpenACC runtime entry points from libgomp, and several files additionally require CUDA, HSA, HIP, or profiling headers supplied by the platform.

## Integration Points
The source integrates with libgomp's OpenACC runtime, the device plugin selected for the active accelerator, and the DejaGNU harness that drives expected success or failure modes. For profiling files, the OpenACC tools interface is the key seam: the runtime must invoke externally registered callbacks with stable structure layouts and event ordering.

## Risks
Many failures here are device- and plugin-specific, so the same source may expose bugs only on one accelerator family or only when particular runtime diagnostics are enabled.

## Test/Build Signals
DejaGNU treats this as a runtime test; success means the process exits cleanly without hitting `abort`, `assert`, or `error stop`. For profiling tests, a useful manual signal is that callback state transitions cover the expected sequence exactly once per event registration pattern.
