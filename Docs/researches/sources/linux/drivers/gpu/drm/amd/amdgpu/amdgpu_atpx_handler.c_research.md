# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_atpx_handler.c

## Purpose
This file implements ACPI ATPX handling for AMD PowerXpress/switchable graphics systems. It detects systems with integrated/discrete GPU switching, validates supported ACPI ATPX functions, handles dGPU power and mux switching callbacks, applies platform quirks, and registers AMDGPU with `vga_switcheroo`.

## Important APIs/Data Structures
- Public status/query functions are `amdgpu_has_atpx()`, `amdgpu_has_atpx_dgpu_power_cntl()`, and `amdgpu_is_atpx_hybrid()`.
- Registration functions are `amdgpu_register_atpx_handler()` and `amdgpu_unregister_atpx_handler()`.
- `struct amdgpu_atpx_functions` records supported ACPI methods: PX params, power control, display mux, I2C mux, switch start/end, connector mapping, and detection ports.
- `struct amdgpu_atpx` stores the ACPI handle, function bits, hybrid flag, and display-power requirement flag.
- Static global `amdgpu_atpx_priv` stores detection state, bridge PM usability, quirks, ACPI handles, and the active ATPX descriptor.
- Packed structures mirror ATPX buffers for verify-interface, PX parameters, power control, and mux commands.

## Control Flow
- Detection scans VGA and display-other PCI devices, probes each ACPI device for an `ATPX` method, counts display devices, checks upstream bridge D3 support, and applies hard-coded quirks by PCI/subsystem IDs.
- If exactly two display devices and an ATPX handle are found, detection records the ACPI path, marks ATPX detected, stores bridge PM usability, verifies the interface, validates PX parameters, and returns true.
- Interface verification calls ATPX function `VERIFY_INTERFACE`, validates the output buffer size, logs version/function bits, and sets booleans from the function mask.
- Validation optionally calls `GET_PX_PARAMETERS`, interprets valid flags, forces mux or power support when flags imply it, handles Microsoft hybrid graphics policy, and records whether the dGPU must be powered for display enumeration.
- Switch callbacks call ACPI switch-start, display mux, I2C mux, and switch-end functions in sequence. Power-state callbacks ignore IGD and route dGPU power on/off through `POWER_CONTROL`, delaying 200 ms after power down.
- Registration installs a `vga_switcheroo_handler` only when detection succeeds; unregister removes it.

## Dependencies
- Kernel ACPI evaluation, PCI class/device walking, sleep delay, and `vga_switcheroo`.
- AMD ACPI ATPX constants from `amd_acpi.h`.
- AMDGPU core state is used for module-level registration but most logic is ACPI/PCI based.

## Integration Points
- AMDGPU module/device initialization can register this handler so Linux switcheroo userspace and runtime PM can switch GPUs or power the dGPU.
- BIOS fetching in `amdgpu_bios.c` uses ATRM separately, but both ATPX and ATRM are ACPI mechanisms important on dual-GPU laptops.
- Hybrid-graphics handling respects bridge D3 support to choose between ACPI power control and PCIe port power management.

## Risks
- ACPI buffer parsing checks only minimum sizes before copying; firmware returning malformed buffers can still affect feature detection.
- The global singleton state assumes one switchable graphics topology; multiple independent ATPX topologies are not modeled.
- Detection requires exactly two display-class devices, so unusual systems can be skipped even if ATPX exists.
- Power-control behavior changes when bridge PM is usable or quirks force ATPX; incorrect quirking can leave dGPU power transitions broken.
- `amdgpu_atpx_switchto()` ignores return values from individual ACPI switch steps and always returns 0.

## Test/Build Signals
- Compile coverage requires ACPI and `vga_switcheroo` headers.
- Runtime signals include detection logs for ATPX version/functions, `vga_switcheroo` handler registration, successful dGPU power on/off, mux switching, and hybrid graphics detection.
- Hardware validation should include ordinary ATPX PX systems, Microsoft hybrid graphics systems with bridge D3, and listed quirked A+A laptop boards.
