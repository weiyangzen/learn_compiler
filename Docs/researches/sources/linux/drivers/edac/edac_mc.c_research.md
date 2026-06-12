# Research: sources/linux/drivers/edac/edac_mc.c

## Purpose
This file is the core implementation of the EDAC memory-controller subsystem. It allocates `mem_ctl_info` objects and their DIMM/csrow/channel topology, registers MCs globally and in sysfs, runs polling workqueues, maps reported events onto DIMMs and counters, performs optional software scrubbing, and emits trace/log output for CE/UE events.

## Important APIs/data structures
- Global `mem_ctls_mutex`, `mc_devices`, and `edac_mc_owner`: registration state and ownership guard that prevents conflicting EDAC MC providers from coexisting.
- `edac_mc_alloc()`: allocates an `mci`, copies layer definitions, sets up the device object, allocates private state, csrows, channels, and DIMMs, and computes legacy compatibility fields.
- `edac_mc_add_mc_with_groups()` / `edac_mc_del_mc()`: core registration and teardown paths for MCs.
- `edac_mc_workq_function()` and `edac_mc_reset_delay_period()`: shared polling scheduler for all polled MCs.
- `edac_mc_find_csrow_by_page()`: compatibility helper for mapping a page to a csrow.
- `edac_raw_mc_handle_error()` and `edac_mc_handle_error()`: central error-reporting path that normalizes layer positions, collects DIMM labels and location text, updates counters, triggers tracepoints/logging, and optionally scrubs corrected pages.
- `edac_mc_scrub_block()`: architecture-assisted software scrub entrypoint used when MCs request `SCRUB_SW_SRC`.

## Control flow
- Low-level drivers call `edac_mc_alloc()` with an MC number and layer description; the function allocates csrows/channels/DIMMs, initializes default labels and location arrays, and prepares the embedded `struct device`.
- `edac_mc_add_mc_with_groups()` verifies subsystem ownership, inserts the `mci` into the global list, stamps `start_time`, creates sysfs/debugfs nodes, and either starts polling work or marks the controller interrupt-driven.
- Polled MCs repeatedly run `mci->edac_check()` via delayed work when global `edac_op_state` is `EDAC_OPSTATE_POLL`.
- On driver-reported errors, `edac_mc_handle_error()` validates layer indices, finds all matching DIMMs, aggregates labels and grain size, updates old csrow/channel counters, formats a location string, and forwards to `edac_raw_mc_handle_error()`.
- `edac_raw_mc_handle_error()` emits RAS trace events, logs through `edac_ce_error()` or `edac_ue_error()`, updates MC/DIMM counters, and triggers software scrubbing or panic policy as needed.
- `edac_mc_del_mc()` removes the `mci` from the global list, stops work if present, removes sysfs/debugfs, clears owner state if this was the last MC, and returns the detached controller for final free.

## Dependencies
- Kernel device model, workqueues, RCU/list primitives, page mapping helpers, and optional `CONFIG_EDAC_ATOMIC_SCRUB` support.
- EDAC sysfs/debugfs helpers from sibling files.
- RAS trace integration through `<ras/ras_event.h>`.

## Integration points
- Every memory-controller driver in this directory ultimately targets this file’s allocation, registration, and error-reporting APIs.
- The owner lockout allows only one EDAC MC provider module name at a time, coordinating with alternatives such as GHES-based reporting.
- Labels, location strings, counters, trace events, sysfs files, and debugfs injection all converge here.

## Risks
- This file bridges modern layer-based DIMM descriptions to older csrow/channel compatibility APIs, so subtle mismatches can surface in counters or location decoding.
- Global ownership by module name is simple but coarse; unusual mixed-provider environments can fail registration.
- Counter and label attribution depends on low-level drivers supplying consistent layer positions and grain sizes.
- Software scrub only works if the reported page/address mapping is correct; bad `ctl_page_to_phys()` implementations can scrub the wrong memory.

## Test/build signals
- Core subsystem file with many exported symbols; a broad set of EDAC drivers depends on it.
- Runtime validation includes MC sysfs creation, debugfs fake injection support, RAS trace emission, and CE/UE counter/log updates.
- `CONFIG_RAS` and `CONFIG_EDAC_ATOMIC_SCRUB` change behavior materially, making them important build signals.
