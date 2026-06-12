# Research: sources/linux/drivers/acpi/acpica/hwtimer.c

**Purpose**
This file exposes public ACPICA interfaces for the ACPI PM timer: querying timer width, reading the current tick counter, and computing elapsed microseconds between two samples.

**Important APIs/Data Structures**
- `acpi_get_timer_resolution(u32 *resolution)`: reports 24-bit vs 32-bit timer width from `acpi_gbl_FADT.flags`.
- `acpi_get_timer(u32 *ticks)`: reads `acpi_gbl_FADT.xpm_timer_block`.
- `acpi_get_timer_duration(u32 start_ticks, u32 end_ticks, u32 *time_elapsed)`: handles one rollover and converts ticks to microseconds.
- `acpi_gbl_FADT`: source of PM timer presence, GAS address, and width flag.

**Control Flow**
Each API validates output pointers first. `acpi_get_timer` and `acpi_get_timer_duration` reject platforms without an optional PM timer by returning `AE_SUPPORT`. Duration calculation special-cases equal timestamps, computes a rollover-aware delta for either 24-bit or 32-bit mode, then uses `acpi_ut_short_divide` to convert `delta_ticks * ACPI_USEC_PER_SEC` by `ACPI_PM_TIMER_FREQUENCY`.

**Dependencies**
Depends on generic-address hardware read support (`acpi_hw_read`), FADT globals, and the utility divider for 64-bit arithmetic on platforms where plain division may be abstracted.

**Integration Points**
These functions are exported ACPICA interfaces. Callers elsewhere in ACPICA or kernel ACPI glue can use them as a stable timing source that continues across CPU C-state transitions.

**Risks**
The duration helper explicitly supports only one timer rollover, so long measurements can silently miscompute. Incorrect FADT timer width or missing timer GAS data would also invalidate results.

**Test/Build Signals**
All three functions are `ACPI_EXPORT_SYMBOL` interfaces, so ABI stability matters. The code is compiled only for non-reduced hardware and contains clear edge-condition behavior worth testing: null outputs, absent PM timer, equal timestamps, and 24-bit rollover cases.
