# Research: sources/linux/include/linux/arm_sdei.h

## Purpose
This header defines Linux interfaces for the Arm Software Delegated Exception Interface (SDEI), including event registration, event handling, GHES integration, and optional architecture hooks.

## Important APIs and Data Structures
`sdei_event_callback` is the callback type invoked in NMI context with an event number, interrupted registers, and caller data. Public APIs include `sdei_event_register()`, `sdei_event_unregister()`, `sdei_event_enable()`, `sdei_event_disable()`, `sdei_register_ghes()`, and `sdei_unregister_ghes()`. Under `CONFIG_ARM_SDE_INTERFACE`, arch helpers include `sdei_mask_local_cpu()`, `sdei_unmask_local_cpu()`, `acpi_sdei_init()`, and `sdei_handler_abort()`, with no-op stubs otherwise. `struct sdei_registered_event` stores interrupted registers, callback pointer/data, event number, and priority. `sdei_event_handler()` is the architecture entry point for delivered events, and `sdei_api_event_context()` retrieves extra event context.

## Control Flow
Clients register firmware-described events, enable them, and receive callbacks when the architecture entry path calls `sdei_event_handler()`. Unregistration may return `-EINPROGRESS`, requiring callers to retry. GHES helpers register normal and critical callbacks for firmware-first error reporting.

## Dependencies
The header includes `uapi/linux/arm_sdei.h` and `acpi/ghes.h`; with `CONFIG_ARM_SDE_INTERFACE` it also includes `asm/sdei.h`. It uses `struct pt_regs`, GHES structures, and an overridable `sdei_arch_get_entry_point()` macro.

## Integration Points
SDEI integrates firmware event delivery, ACPI initialization, CPU-local masking, GHES RAS/error handling, and architecture exception vectors. Registered events can be private per-CPU or shared, according to implementation-managed state.

## Risks
Callbacks run in NMI context, so they must avoid sleeping and must obey strict locking rules. Unregister flow can be asynchronous. `struct sdei_registered_event` is passed through firmware/entry paths, so lifetime and per-CPU placement are critical. Stubbed mask/unmask helpers return success even without SDEI support.

## Test and Build Signals
Build signals include `CONFIG_ARM_SDE_INTERFACE` and GHES users. Runtime signals include firmware event registration/enabling, callback execution on the expected CPU, GHES error notification, successful repeated unregister handling, and CPU hotplug or masking behavior.
