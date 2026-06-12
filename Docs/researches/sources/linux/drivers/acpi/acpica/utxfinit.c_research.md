# Research: sources/linux/drivers/acpi/acpica/utxfinit.c

## Purpose
This file provides the exported multi-stage initialization entry points for ACPICA. It divides subsystem bring-up into global setup, hardware/event enabling, and namespace/device initialization so hosts can control how far initialization proceeds.

## Important APIs/Data Structures
The three exported APIs are `acpi_initialize_subsystem()`, `acpi_enable_subsystem()`, and `acpi_initialize_objects()`. They operate mostly through ACPICA global startup flags such as `ACPI_SUBSYSTEM_INITIALIZE`, `ACPI_INITIALIZED_OK`, and the various `ACPI_NO_*` option bits passed by callers.

## Control Flow
`acpi_initialize_subsystem()` is the first stage: it marks startup state, initializes the OSL, initializes ACPICA globals, creates global mutexes, initializes the namespace root, and seeds the `_OSI` interface list. `acpi_enable_subsystem()` then exits early-initialization mode, optionally maps the FACS, enables ACPI mode, initializes fixed/GPE events, and installs SCI/global-lock handlers unless suppressed by flags. `acpi_initialize_objects()` finishes the process by initializing namespace devices and regions, purging caches on the assumption that table load inflated them, and finally setting `ACPI_INITIALIZED_OK`.

## Dependencies
This file depends on the OSL, global initialization, mutex creation, namespace initialization, table/FACS support, event setup, and cache-purge helpers from other ACPICA modules. Several hardware-related branches are compiled out under `ACPI_REDUCED_HARDWARE`.

## Integration Points
These entry points define the public ACPICA bring-up contract for host kernels and user-mode ACPICA environments. The staged design lets a caller load tables and namespace state before deciding whether to enable hardware, install handlers, or run device/region initialization.

## Risks
Ordering is the main risk: hardware/event setup must not happen before the required low-level structures exist, and later namespace/device initialization assumes the earlier stages succeeded. Flags such as `ACPI_NO_FACS_INIT`, `ACPI_NO_EVENT_INIT`, and `ACPI_NO_DEVICE_INIT` intentionally create partial-initialization modes, so callers must understand the resulting capability surface.

## Test/Build Signals
Key validation includes successful progression through all three phases, correct short-circuiting on intermediate failures, expected behavior when individual `ACPI_NO_*` flags are set, and correct setting of `acpi_gbl_early_initialization` and `ACPI_INITIALIZED_OK`. Reduced-hardware builds should also verify that hardware-specific branches disappear cleanly.
