# Research: sources/linux/drivers/acpi/acpica/evxfgpe.c

## Purpose
`evxfgpe.c` is the external ACPICA API surface for general-purpose events. It covers global GPE initialization, per-GPE runtime control, wakeup configuration, block installation/removal, dispatch helpers, and GPE device lookup.

## Important APIs and data structures
- Initialization/control: `acpi_update_all_gpes()`, `acpi_enable_gpe()`, `acpi_disable_gpe()`, `acpi_set_gpe()`, `acpi_mask_gpe()`, `acpi_clear_gpe()`, `acpi_finish_gpe()`.
- Wake handling: `acpi_mark_gpe_for_wake()`, `acpi_setup_gpe_for_wake()`, `acpi_set_gpe_wake_mask()`, `acpi_enable_all_wakeup_gpes()`.
- Bulk operations: `acpi_disable_all_gpes()`, `acpi_enable_all_runtime_gpes()`, `acpi_any_gpe_status_set()`.
- Enumeration/block management: `acpi_install_gpe_block()`, `acpi_remove_gpe_block()`, `acpi_get_gpe_device()`.
- Data structures: `struct acpi_gpe_event_info`, `struct acpi_gpe_register_info`, `struct acpi_gpe_notify_info`, `struct acpi_gpe_block_info`, `struct acpi_gpe_device_info`.

## Control flow
`acpi_update_all_gpes()` serializes on `ACPI_MTX_EVENTS`, calls `acpi_ev_walk_gpe_list(acpi_ev_initialize_gpe_block, ...)`, marks `acpi_gbl_all_gpes_initialized`, and immediately polls for already-triggered edge GPEs if needed.

Per-GPE runtime APIs all resolve a `struct acpi_gpe_event_info` under `acpi_gbl_gpe_lock`. `acpi_enable_gpe()` and `acpi_disable_gpe()` manipulate reference counts through `acpi_ev_add_gpe_reference()` and `acpi_ev_remove_gpe_reference()`. `acpi_set_gpe()` bypasses reference counting and directly calls `acpi_hw_low_set_gpe()` while toggling `disable_for_dispatch`. `acpi_mask_gpe()` delegates to `acpi_ev_mask_gpe()`.

Wake configuration splits into two models. `acpi_mark_gpe_for_wake()` just sets `ACPI_GPE_CAN_WAKE`. `acpi_setup_gpe_for_wake()` also constructs implicit-notify state: it validates a device node, allocates `struct acpi_gpe_notify_info`, converts handler-less GPEs to notify-dispatch mode, de-duplicates device registrations, links the notify list, and marks wake capability.

Block installation validates that the handle is a device node with no existing object, creates the block via `acpi_ev_create_gpe_block()`, lazily creates an attached `ACPI_TYPE_DEVICE` object if needed, and stores the resulting block in `obj_desc->device.gpe_block`. Removal deletes the block and clears that pointer.

## Dependencies
- Event core helpers from `acevents.h`: walk, detect, mask, initialize, create, delete, finish, and reference-count operations.
- Namespace validation and object attachment from `acnamesp.h`.
- Hardware GPE primitives such as `acpi_hw_low_set_gpe()`, `acpi_hw_clear_gpe()`, `acpi_hw_get_gpe_status()`, `acpi_hw_enable_all_runtime_gpes()`.

## Integration points
- Interrupt-side detection in `evsci.c` consumes the GPE configuration established here.
- External GPE handler registration in `evxface.c` rewrites `struct acpi_gpe_event_info` dispatch state that these APIs later inspect and control.
- Wake-device enumeration via `_PRW` evaluation depends on `acpi_setup_gpe_for_wake()`.

## Risks
- Many operations are lock-sensitive and intentionally drop/reacquire the GPE lock when polling or dispatching edge-triggered GPEs.
- `acpi_set_gpe()` deliberately bypasses reference counting; misuse can desynchronize firmware/runtime ownership assumptions.
- Wake implicit-notify setup mutates dispatch mode in place and assumes level-triggered semantics for compatibility.

## Test/build signals
- Entire file is compiled only for `!ACPI_REDUCED_HARDWARE`.
- High-value signals include correct GPE reference transitions, wake-mask updates on `enable_for_wake`, successful block creation/removal, and polling paths draining preexisting edge events after enablement.
