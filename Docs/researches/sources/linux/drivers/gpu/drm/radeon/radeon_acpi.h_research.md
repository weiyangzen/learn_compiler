# Research: sources/linux/drivers/gpu/drm/radeon/radeon_acpi.h

## Purpose

`radeon_acpi.h` is the Radeon driver's local contract for AMD GPU ACPI control methods. It does not implement execution logic; it defines function IDs, capability masks, request flags, enum-like values, and optional PowerXpress handler prototypes used by the ACPI-facing Radeon code. The file documents four firmware interfaces:

- `ATIF`, the general graphics-driver-to-system-BIOS interface for notifications, display switching, lid state, panel expansion, TV standard, brightness, thermal, power-source, and external GPU information.
- `ATPX`, the PowerXpress interface for hybrid graphics switching, display/I2C muxing, and discrete GPU power control.
- `ATRM`, described as a VBIOS ROM access method for discrete GPUs on PowerXpress systems, though no constants are defined for it here.
- `ATCS`, the AMD chipset interface for docking/external state and PCIe performance or lane-width requests.

## Important APIs and Data Structures

The file forward-declares `struct radeon_device` and `struct acpi_bus_event`; these indicate integration with Radeon device state and ACPI event delivery without requiring full type definitions in this header.

The important exported API surface is preprocessor constants:

- `ATIF_FUNCTION_*` values identify ATIF method calls such as `VERIFY_INTERFACE`, `GET_SYSTEM_PARAMETERS`, `GET_SYSTEM_BIOS_REQUESTS`, `SELECT_ACTIVE_DISPLAYS`, `GET_LID_STATE`, TV-standard accessors, panel-expansion accessors, temperature notification, graphics-device enumeration, and external GPU information.
- `ATIF_*_SUPPORTED` masks encode firmware-reported notification and function availability.
- `ATIF_*_REQUEST` masks encode pending BIOS requests returned by `GET_SYSTEM_BIOS_REQUESTS`.
- `ATIF_LCD1`, `ATIF_CRT1`, `ATIF_DFP*`, and related bits define display vectors passed to and returned from display-selection operations.
- `ATPX_FUNCTION_*`, `ATPX_*_SUPPORTED`, and `ATPX_*` flags describe hybrid-graphics capabilities, power state requests, mux selection, connector mapping, HPD IDs, and DDC IDs.
- `ATCS_FUNCTION_*`, `ATCS_*_SUPPORTED`, `ATCS_*` request/return constants, and PCIe performance-level values define chipset-level PCIe and docking interactions.

When `CONFIG_VGA_SWITCHEROO` is enabled, the header declares:

- `radeon_register_atpx_handler()`
- `radeon_unregister_atpx_handler()`
- `radeon_has_atpx_dgpu_power_cntl()`
- `radeon_is_atpx_hybrid()`
- `radeon_has_atpx()`
- `radeon_atpx_dgpu_req_power_for_displays()`

These prototypes expose ATPX/PowerXpress capability and handler registration to other Radeon code compiled with switcheroo support.

## Control Flow

There is no executable control flow in this header. The documented ACPI protocol implies this sequence for consumers:

1. Verify an ACPI interface with `*_FUNCTION_VERIFY_INTERFACE`.
2. Read supported function and notification masks.
3. For ATIF, read system parameters to discover how firmware reports notifications.
4. On a supported ACPI notification, call `ATIF_FUNCTION_GET_SYSTEM_BIOS_REQUESTS`.
5. Branch on the returned request bits, then issue follow-up operations such as display selection, brightness handling, thermal notification, or power-state handling.
6. For ATPX, query PowerXpress parameters before using power control, display mux, I2C mux, and switch-start/end notifications.
7. For ATCS, query external state or issue PCIe performance/lane-width requests and interpret return values.

## Dependencies

This header depends only on include guards and C preprocessor constants. Its conditional prototype block depends on `CONFIG_VGA_SWITCHEROO`. It assumes ACPI buffer layouts described in comments, fixed-width integer sizes in firmware payloads, Radeon device state, and ACPI event types supplied elsewhere.

## Integration Points

The constants are intended for Radeon ACPI implementation code that evaluates ACPI methods and decodes binary buffers. The `CONFIG_VGA_SWITCHEROO` prototypes integrate Radeon ATPX support with Linux VGA switcheroo for hybrid GPU systems. Display-vector constants bridge ACPI firmware display identities to the driver's display-detection and active-display selection paths. PCIe performance constants bridge chipset firmware policy to Radeon link-speed or bus-width management.

## Risks

The primary risk is protocol drift or firmware non-compliance. The header documents byte/word/dword layouts, and consumers must validate returned buffer sizes and supported-function masks before indexing fields. Many values are bit masks shared with platform firmware, so an incorrect constant can misroute display switching, mux selection, brightness, power, or PCIe performance requests. Conditional switcheroo declarations also mean callers must guard ATPX helper use by configuration. Several comments contain spelling mistakes, but they do not alter the ABI.

## Test and Build Signals

Build coverage comes from compiling Radeon ACPI users with and without `CONFIG_VGA_SWITCHEROO`; missing prototypes or constants should surface as compile errors. Runtime signals would be ACPI method discovery, successful `VERIFY_INTERFACE` parsing, correct handling of Notify events, and PowerXpress switching behavior on hybrid systems. Negative testing should include unsupported function masks, short ACPI buffers, unavailable ATPX/ATIF methods, and systems whose firmware advertises no dGPU power-control support.
