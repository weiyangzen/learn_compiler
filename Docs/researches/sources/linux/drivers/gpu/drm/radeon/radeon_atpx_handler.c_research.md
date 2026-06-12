# Research: sources/linux/drivers/gpu/drm/radeon/radeon_atpx_handler.c

## Purpose

This file implements AMD/ATI ATPX ACPI support for hybrid graphics and GPU switching. It detects ACPI ATPX methods on dual-GPU systems, validates supported switching and power-control functions, exposes status helpers, and registers a `vga_switcheroo` handler that can switch display/I2C muxes and power the discrete GPU.

## Important APIs/Data Structures

- Public status helpers: `radeon_has_atpx()`, `radeon_has_atpx_dgpu_power_cntl()`, `radeon_is_atpx_hybrid()`, and `radeon_atpx_dgpu_req_power_for_displays()`.
- Registration APIs: `radeon_register_atpx_handler()` and `radeon_unregister_atpx_handler()`.
- `struct radeon_atpx_functions` records supported ACPI functions such as PX parameters, power control, display mux, I2C mux, switch start/end, and connector mapping.
- `struct radeon_atpx` stores the ATPX ACPI handle plus hybrid/power flags.
- `radeon_atpx_priv` is the singleton runtime state for detected ATPX support, bridge PM usability, the ACPI device handle, and parsed function state.
- Packed ACPI payload structs include `atpx_verify_interface`, `atpx_px_params`, `atpx_power_control`, and `atpx_mux`.

## Control Flow

- `radeon_register_atpx_handler()` calls `radeon_atpx_detect()`, and only registers with `vga_switcheroo` when an ATPX-capable two-display-device system is found.
- Detection scans VGA-class PCI devices and non-VGA display devices, searches each ACPI device for an `ATPX` method, counts display devices, records whether upstream bridge D3 power management is available, and initializes the ATPX interface.
- Initialization calls `radeon_atpx_verify_interface()` to execute `ATPX_FUNCTION_VERIFY_INTERFACE`, parse the function bitmask, and then calls `radeon_atpx_validate()` to fetch PX parameters and force-enable required mux or power-control operations based on valid flags.
- The `vga_switcheroo_handler` callbacks map requested clients to ATPX integrated/discrete IDs. `switchto` sends start notification, display mux switch, I2C mux switch, and end notification. `power_state` controls only the discrete GPU.
- ACPI calls are funneled through `radeon_atpx_call()`, which builds a two-argument ACPI object list, optionally passes a buffer payload, evaluates the method, and returns the allocated ACPI object buffer.

## Dependencies

- Depends on Linux ACPI APIs (`acpi_evaluate_object()`, `acpi_get_handle()`, `acpi_get_name()`), PCI enumeration helpers, and upstream bridge D3 state.
- Depends on `vga_switcheroo` for runtime GPU switching registration and callback contracts.
- Uses ATPX constants and declarations from `radeon_acpi.h`.
- Uses kernel allocation/logging and `msleep()` for post-power-off delay handling.

## Integration Points

- The radeon driver calls register/unregister during module or device lifecycle to make ATPX systems available to `vga_switcheroo`.
- Other radeon paths query the public ATPX helpers to decide whether dynamic power control and hybrid graphics behavior are available.
- ACPI firmware is the authority for display muxes, I2C/HPD muxes, and discrete GPU power state on supported laptops.
- PCI bridge D3 support changes behavior for Microsoft Hybrid Graphics systems by letting bridge PM replace legacy ATPX power-control methods.

## Risks

- ATPX support is singleton state. Multiple GPUs and detection order rely on the ACPI handle selected during PCI scanning.
- ACPI buffers are trusted after minimal size checks. Malformed firmware can produce short buffers or inconsistent flags.
- `radeon_atpx_validate()` changes supported-function flags based on PX parameter bits, so firmware quirks can alter control flow even when verify-interface did not advertise those functions.
- Power sequencing includes a required 200 ms delay after discrete GPU power-off; removing it can break hardware state transitions.
- Detection only registers when exactly two display devices are counted with ATPX present, so systems with unusual enumeration may not get a switcheroo handler.

## Test/Build Signals

- Build signal: requires ACPI, PCI, and `vga_switcheroo` symbols plus ATPX constants from radeon ACPI headers.
- Boot/probe signal: successful detection logs the ACPI ATPX path and ATPX version/function bitmask.
- Runtime signal: `vga_switcheroo` operations should call the mux and power callbacks without ACPI evaluation errors.
- Failure signal: ACPI evaluation failures log formatted ACPI exceptions; invalid ATPX buffers log size errors and prevent handler initialization.
