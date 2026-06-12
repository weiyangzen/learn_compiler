# Research: sources/linux/drivers/acpi/acpica/evxfevnt.c

## Purpose
`evxfevnt.c` provides external interfaces for switching the platform into and out of ACPI mode and for controlling/querying fixed ACPI events. It is the hardware-facing public layer for enable, disable, clear, and status operations on fixed events.

## Important APIs and data structures
- `acpi_enable()`: transitions the system into ACPI mode.
- `acpi_disable()`: transitions back to legacy mode.
- `acpi_enable_event()`, `acpi_disable_event()`: manipulate fixed-event enable bits.
- `acpi_clear_event()`: clears a fixed-event status bit.
- `acpi_get_event_status()`: synthesizes an `acpi_event_status` from handler presence and hardware bits.
- Key globals/tables: `acpi_gbl_fadt_index`, `acpi_gbl_reduced_hardware`, `acpi_gbl_fixed_event_info[]`, `acpi_gbl_fixed_event_handlers[]`.

## Control flow
`acpi_enable()` first checks that FADT data exists and exits early for reduced-hardware systems. It short-circuits if `acpi_hw_get_mode()` already reports ACPI mode, otherwise calls `acpi_hw_set_mode(ACPI_SYS_MODE_ACPI)` and polls for up to 30,000 iterations with `acpi_os_stall(100)` until the hardware reports success. Failure to observe the mode switch returns `AE_NO_HARDWARE_RESPONSE`.

`acpi_disable()` is simpler: reduced-hardware systems no-op, legacy mode short-circuits, otherwise `acpi_hw_set_mode(ACPI_SYS_MODE_LEGACY)` is issued.

Fixed-event enable/disable paths validate the event index, write the corresponding bit-register ID from `acpi_gbl_fixed_event_info[event]`, then re-read the register to verify the hardware reflected the requested state. `acpi_clear_event()` writes the status-register bit. `acpi_get_event_status()` inspects whether a handler is installed and reads both enable and status registers to populate the returned status flags.

## Dependencies
- Low-level hardware helpers such as `acpi_hw_get_mode()`, `acpi_hw_set_mode()`, `acpi_write_bit_register()`, and `acpi_read_bit_register()`.
- Table metadata from `actables.h` and the FADT index/global reduced-hardware state.
- Utility naming via `acpi_ut_get_event_name()` for diagnostics.

## Integration points
- `evxface.c` uses these APIs when installing or removing fixed-event handlers so hardware state changes follow handler registration.
- SCI dispatch in `evsci.c` eventually relies on correct fixed-event enable/state programming handled here.
- ACPICA initialization and shutdown sequences call `acpi_enable()` and `acpi_disable()`.

## Risks
- Hardware verification is explicit. A write that appears to succeed but does not read back correctly becomes a visible `AE_NO_HARDWARE_RESPONSE`.
- Mode-transition polling is bounded and platform dependent; slow or broken firmware can fail enablement despite the request being issued.
- Reduced-hardware systems always short-circuit, so callers must not assume traditional fixed-event hardware exists.

## Test/build signals
- Entire file is excluded on `ACPI_REDUCED_HARDWARE`.
- The primary runtime signals are ACPI/legacy mode transitions succeeding, fixed-event enable bits reading back correctly, and `acpi_get_event_status()` accurately reflecting installed handlers plus hardware enable/status bits.
