# Research: sources/linux/drivers/acpi/acpica/evsci.c

## Purpose
`evsci.c` implements the core SCI and GPE interrupt entry points for ACPICA on non-reduced-hardware systems. It bridges the host OS interrupt layer with ACPICA event dispatch by installing the SCI ISR, routing fixed events and GPEs, and maintaining the host-installed SCI handler list.

## Important APIs and data structures
- `acpi_ev_sci_dispatch()`: walks `acpi_gbl_sci_handler_list` and invokes each registered host SCI callback under `acpi_gbl_gpe_lock`.
- `acpi_ev_sci_xrupt_handler()`: main SCI ISR; dispatches fixed events, GPEs, then host SCI handlers.
- `acpi_ev_gpe_xrupt_handler()`: lighter ISR variant that only services GPEs.
- `acpi_ev_install_sci_handler()`: installs the OS interrupt handler via `acpi_os_install_interrupt_handler()`.
- `acpi_ev_remove_all_sci_handlers()`: removes the OS interrupt handler and frees the linked list of `struct acpi_sci_handler_info`.
- Key globals: `acpi_gbl_sci_handler_list`, `acpi_gbl_gpe_lock`, `acpi_gbl_FADT.sci_interrupt`, `acpi_gbl_gpe_xrupt_list_head`, `acpi_sci_count`.

## Control flow
SCI delivery enters `acpi_ev_sci_xrupt_handler()`. That handler assumes ACPICA has already enabled ACPI mode, then:
1. calls `acpi_ev_fixed_event_detect()`,
2. calls `acpi_ev_gpe_detect()` with the interrupt context’s `struct acpi_gpe_xrupt_info`,
3. calls `acpi_ev_sci_dispatch()` to fan out to OS-installed SCI callbacks,
4. increments `acpi_sci_count` and returns a handled/not-handled bitmask.

`acpi_ev_sci_dispatch()` is list-based. It acquires `acpi_gbl_gpe_lock`, iterates the handler list, ORs together each callback’s interrupt status, then releases the lock. `acpi_ev_remove_all_sci_handlers()` first asks the OS to remove the top-level SCI ISR, then frees all registered handlers under the same lock.

## Dependencies
- ACPICA event core from `acevents.h`: fixed-event and GPE detection helpers.
- OS services: `acpi_os_install_interrupt_handler()`, `acpi_os_remove_interrupt_handler()`, spinlock primitives.
- FADT-derived SCI vector from `acpi_gbl_FADT`.

## Integration points
- External SCI handler registration in `evxface.c` populates `acpi_gbl_sci_handler_list`, and this file consumes that list at interrupt time.
- GPE interrupt-only paths can use `acpi_ev_gpe_xrupt_handler()` directly for block-specific interrupts.
- SCI install/remove is part of subsystem bring-up and shutdown sequencing.

## Risks
- Callback execution happens while holding `acpi_gbl_gpe_lock`, so handler latency or reentrancy mistakes can directly affect interrupt responsiveness.
- Ordering matters: fixed events, then GPEs, then host callbacks. Consumers that assume a different order may observe already-cleared state.
- `acpi_ev_remove_all_sci_handlers()` assumes the OS-level interrupt disable is sufficient; it does not reset hardware enable state.

## Test/build signals
- Entire file is compiled only when `!ACPI_REDUCED_HARDWARE`.
- Build dependencies are limited to ACPICA event headers and OS interrupt hooks.
- Useful behavioral signals are successful SCI install/removal, incrementing `acpi_sci_count`, and correct handled/not-handled propagation through the OS interrupt layer.
