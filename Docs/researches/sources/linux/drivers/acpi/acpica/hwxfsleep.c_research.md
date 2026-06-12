# Research: sources/linux/drivers/acpi/acpica/hwxfsleep.c

**Purpose**
This file exposes the high-level ACPI sleep/wake interfaces used by the OS-facing layer: setting firmware waking vectors, preparing sleep, entering sleep, and performing the two-stage resume path.

**Important APIs/Data Structures**
- `acpi_set_firmware_waking_vector(...)` and internal `acpi_hw_set_firmware_waking_vector(...)`.
- `acpi_enter_sleep_state_s4bios()`: legacy S4 BIOS request path.
- `acpi_enter_sleep_state_prep(u8 sleep_state)`: fetches sleep types and runs `_PTS`/`_SST`.
- `acpi_enter_sleep_state(u8 sleep_state)`: dispatches to legacy or extended hardware backend.
- `acpi_leave_sleep_state_prep(u8 sleep_state)` and `acpi_leave_sleep_state(u8 sleep_state)`.
- Uses `struct acpi_table_facs`, `struct acpi_object_list`, and global sleep type caches.

**Control Flow**
Wake-vector setup always writes the 32-bit vector and conditionally writes or clears the 64-bit vector based on FACS revision/length. Sleep preparation resolves target and S0 sleep types, invokes `_PTS`, derives an `_SST` indicator value from the requested sleep state, and issues `_SST`. Actual sleep entry validates sleep-type ranges and chooses `acpi_hw_legacy_sleep` vs `acpi_hw_extended_sleep` depending on reduced-hardware mode. Resume is intentionally split into prep and completion functions, again dispatching to legacy or extended backends.

**Dependencies**
Relies on namespace method evaluation (`acpi_evaluate_object`), sleep-type extraction from `hwxface.c`, FADT/FACS globals, port I/O for S4 BIOS, and both legacy and extended hardware sleep implementations.

**Integration Points**
This is the public sleep orchestration layer above `hwsleep.c`. It coordinates AML methods like `_PTS` and `_SST` with hardware backends and supplies firmware waking vectors used by platform resume trampolines.

**Risks**
Global sleep-type caching creates ordering sensitivity: prep must run before entry. Firmware quirks around 64-bit waking vectors and S4 BIOS support are explicitly called out, so platform compatibility is a major risk surface.

**Test/Build Signals**
The functions are exported symbols and should be validated across reduced vs legacy hardware modes, missing `_PTS`/`_SST`, invalid sleep-type values, and S4 BIOS wake polling behavior.
