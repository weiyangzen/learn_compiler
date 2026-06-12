# Research: sources/linux/drivers/acpi/acpica/utinit.c

## Purpose
Initializes and shuts down ACPICA-wide mutable globals, caches, event/GPE lists, namespace roots, and late teardown sequencing.

## Important APIs/data structures
- `acpi_ut_init_globals()` resets global state for a fresh ACPICA startup or warm restart.
- `acpi_ut_subsystem_shutdown()` sequences subsystem termination.
- Private helpers: `acpi_ut_free_gpe_lists()` and `acpi_ut_terminate()`.
- Operates on many mutable globals including mutex info, owner-id masks, GPE lists, root-node struct, and shutdown flags.

## Control flow
Initialization starts by creating caches via `acpi_ut_create_caches()`, then explicitly zeroes or seeds a wide set of globals: address-range lists, mutex bookkeeping, owner-id masks, event counters, GPE state, global handlers, global-lock state, namespace root-node fields, debug stack defaults, and optional disassembler/debug allocation state. Shutdown first rejects duplicate termination, sets the global shutdown/startup flags, then for non-compiler builds terminates event handling and dynamic `_OSI` interfaces, tears down the namespace, destroys tables, frees address/GPE global lists, and finally purges caches.

## Dependencies
- Cache/address cleanup: `acpi_ut_create_caches`, `acpi_ut_delete_caches`, `acpi_ut_delete_address_lists`.
- Event/table/namespace termination: `acpi_ev_terminate`, `acpi_tb_terminate`, `acpi_ns_terminate`, `acpi_ut_interface_terminate`.
- Numerous mutable globals defined across ACPICA.

## Integration points
This is the subsystem-wide lifecycle coordinator underneath ACPICA startup and shutdown. Nearly every other researched file depends on globals initialized here or resources released here.

## Risks
- The file is highly coupled to ACPICA global layout; adding new globals elsewhere without updating init/shutdown can create warm-restart bugs.
- Shutdown intentionally leaves some mutex-object concerns to avoid debugger conflicts, so teardown is not a simple total reset of every OS primitive.
- Feature macros like `ACPI_REDUCED_HARDWARE` and `ACPI_ASL_COMPILER` materially change which resources exist and are freed.

## Test/build signals
- Good regression targets: repeated shutdown call, warm restart after init, reduced-hardware builds, and cache-creation failure propagation.
- Runtime signal is mostly indirect through correct startup behavior and lack of leaked global state between cycles.
