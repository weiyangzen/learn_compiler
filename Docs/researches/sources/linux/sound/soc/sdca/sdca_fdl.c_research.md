# Research: sources/linux/sound/soc/sdca/sdca_fdl.c

## Purpose
This file implements SDCA File Download (FDL) host-side support and function reset. It handles firmware/software-file transfer requests from SDCA extension units, loads SWF payloads from ACPI SWFT or disk firmware, writes them through UMP buffers, and synchronizes function boot with any required FDL transactions.

## Important APIs/Data Structures
Exported APIs are `sdca_reset_function()`, `sdca_fdl_sync()`, `sdca_fdl_process()`, and `sdca_fdl_alloc_state()`. State lives in `struct fdl_state` attached to `sdca_interrupt->priv`, and firmware metadata is stored in `struct sdca_fdl_data`, `struct sdca_fdl_set`, and `struct sdca_fdl_file`.

FDL transfers use `sdca_ump_get_owner_host()`, `sdca_ump_write_message()`, and `sdca_ump_set_owner_device()`. Firmware lookup uses ACPI `struct acpi_sw_file`, kernel firmware loading, PCI subsystem IDs, and DMI strings to construct candidate paths.

## Control Flow
`sdca_reset_function()` writes Entity 0 Function Action reset and polls for completion, treating an unimplemented write as non-fatal. `sdca_fdl_alloc_state()` initializes completions, a timeout delayed work item, and a mutex for one FDL interrupt.

`sdca_fdl_sync()` waits for early FDL interrupts to begin and complete during function boot. It uses a short "no new FDL starts" timeout as completion detection because the spec has no explicit boot-done signal, retries a bounded number of times, and disables FDL IRQs on timeout.

`sdca_fdl_process()` owns the interrupt state machine: verify host owns the UMP buffer, read FDL status, choose a response in `fdl_status_process()`, possibly load and write the next file, write the response status, return buffer ownership to the device, schedule timeout work, or reset the function on error/reset request.

## Dependencies
The file depends on firmware loading, ACPI SWFT table layout, PCI and DMI identification, PM runtime, regmap, SoundWire register encoding, SDCA parser file-set metadata, interrupt state, and UMP helper functions.

## Integration Points
`sdca_class_function.c` registers early FDL IRQs before normal component registration and calls `sdca_fdl_sync()` during boot and resume. `sdca_interrupts.c` invokes `sdca_fdl_process()` from the FDL current-owner IRQ handler. Parsed file-set metadata comes from `sdca_functions.c`.

## Risks
FDL completion inference is heuristic and timeout-driven. Firmware selection prefers a valid disk SWF over ACPI only when version is newer or equal, so malformed firmware headers or missing release paths matter. Timeout handling resets the function, which can disrupt active streams if FDL occurs outside expected boot/resume windows.

## Test/Build Signals
Build with `CONFIG_SND_SOC_SDCA_FDL`. Runtime signals include successful SWF lookup from ACPI or `sdca/<vendor>/<platform>/<file>.bin`, FDL status/response debug traces, completion of `sdca_fdl_sync()` during boot, and no timeout/reset errors.
