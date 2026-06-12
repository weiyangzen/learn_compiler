# Research: sources/linux/drivers/acpi/acpica/evgpe.c

## Purpose
`evgpe.c` is the core GPE runtime engine. It maintains enable masks and reference counts, looks up GPE descriptors, scans GPE blocks at interrupt time, dispatches GPEs to methods or implicit notifies, and performs asynchronous re-enable/finish handling so AML methods and notify chains do not execute in interrupt context.

## Important APIs And Data Structures
- Enable/reference APIs: `acpi_ev_update_gpe_enable_mask()`, `acpi_ev_enable_gpe()`, `acpi_ev_mask_gpe()`, `acpi_ev_add_gpe_reference()`, `acpi_ev_remove_gpe_reference()`.
- Lookup APIs: `acpi_ev_low_get_gpe_info()` and `acpi_ev_get_gpe_event_info()`.
- Interrupt/runtime dispatch: `acpi_ev_gpe_detect()`, `acpi_ev_detect_gpe()`, `acpi_ev_finish_gpe()`, `acpi_ev_gpe_dispatch()`, and `acpi_ev_gpe_xrupt_handler()`.
- Asynchronous helpers: `acpi_ev_asynch_execute_gpe_method()` and `acpi_ev_asynch_enable_gpe()`.
- Core data structures are `struct acpi_gpe_event_info`, `struct acpi_gpe_register_info`, `struct acpi_gpe_block_info`, `struct acpi_gpe_xrupt_info`, and linked `notify_list` chains for implicit-notify dispatch.

## Control Flow
The first control path manages runtime enable policy. `acpi_ev_add_gpe_reference()` increments `runtime_count`, clears stale status on first enable if requested, updates the register’s `enable_for_run` mask, and then hardware-enables the GPE. `acpi_ev_remove_gpe_reference()` is the inverse and disables hardware on the last reference. `acpi_ev_mask_gpe()` provides an unconditional runtime mask/unmask overlay on top of the normal enable logic.

Lookup starts with `acpi_ev_get_gpe_event_info()`, which either searches the permanent FADT-defined GPE blocks or a device-specific GPE block attached to a namespace device object. `acpi_ev_low_get_gpe_info()` performs the actual range validation inside a block.

Interrupt-time scanning is centered on `acpi_ev_gpe_detect()`. With `acpi_gbl_gpe_lock` held, it walks each GPE block on the interrupt line, skips byte registers that have no run or wake enables set, and then checks each individual GPE by temporarily dropping the lock around `acpi_ev_detect_gpe()` so lower-level dispatch can perform more work safely.

Once a GPE is considered active, later control flow branches by dispatch type. `acpi_ev_gpe_dispatch()` distinguishes raw handlers, control methods (`_Lxx`/`_Exx`), and implicit notify lists. For methods or notifies it queues `acpi_ev_asynch_execute_gpe_method()` via `acpi_os_execute()` so the expensive work happens outside interrupt context. That helper either queues device-wake notifications to `acpi_ev_queue_notify_request()` or evaluates the associated method node with `acpi_ns_evaluate()`, then defers final clear/re-enable work to `acpi_ev_asynch_enable_gpe()`. `acpi_ev_finish_gpe()` performs the final bookkeeping and hardware state restoration.

## Dependencies
- Event-manager hardware helpers for low-level enable/disable/clear/status operations.
- Namespace and method evaluation for `_Lxx`/`_Exx` execution.
- Notify infrastructure in `evmisc.c`.
- GPE-block and xrupt infrastructure in `evgpeblk.c`, `evgpeutil.c`, and initialization from `evgpeinit.c`.

## Integration Points
- SCI or dedicated GPE interrupt handlers ultimately call into `acpi_ev_gpe_detect()` or `acpi_ev_gpe_xrupt_handler()`.
- GPE setup APIs and wake/runtime policy elsewhere depend on the reference-count and mask logic here.
- `_Lxx/_Exx` methods loaded later via `Load()` become executable through update paths in `evgpeinit.c`.
- Implicit notify dispatch converges with the generic notify machinery in `evmisc.c`.

## Risks
- Locking is deliberately fine-grained around GPE detection and asynchronous completion; incorrect lock coverage could deadlock interrupt paths or race enable-state restoration.
- Runtime and wake enable masks coexist; bugs here can accidentally break wake functionality while fixing run-time behavior.
- Asynchronous method execution means enable/clear ordering is subtle, especially for edge-triggered versus level-triggered GPEs.
- Device-specific versus FADT block lookup has different lifetimes and assumptions; confusing the two would misroute GPE numbers.

## Test/Build Signals
- Runtime traces in the interrupt and execution debug classes, plus explicit exceptions for method-evaluation failures, provide strong observability.
- High-value tests include edge and level GPEs, masked/unmasked transitions, reference-count saturation/underflow, implicit notify lists, `_Lxx` vs `_Exx`, and asynchronous re-enable after handler completion.
- The module is compiled only for non-reduced-hardware configurations.
