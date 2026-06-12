# Research: sources/linux/drivers/gpu/drm/i915/display/intel_vga.h

## Purpose

`intel_vga.h` declares the i915 display driver's legacy VGA control API. It allows display initialization and teardown code to read VGA registers, disable the VGA plane, and participate in Linux VGA arbitration.

## Important APIs/Data Structures

- `intel_vga_read()` abstracts byte reads from either VGA MMIO or legacy IO ports.
- `intel_vga_disable()` disables the legacy VGA plane and related decode state.
- `intel_vga_register()` and `intel_vga_unregister()` manage VGA arbiter registration.
- `intel_vga_reset_io_mem()` is declared as an exported API for resetting IO/memory decode state, though it is not defined in the listed `intel_vga.c` file.
- The header forward-declares `struct intel_display` and includes Linux integer types.

## Control Flow

The header has no control flow. Its declarations imply a lifecycle where the driver registers with the VGA arbiter, disables VGA during display setup, performs any needed low-level VGA reads through `intel_vga_read()`, and unregisters during teardown.

## Dependencies

The declarations depend on `struct intel_display` as the owner of DRM device, PCI device, platform flags, and MMIO access. Implementations depend on VGA register definitions and PCI/VGA arbiter APIs, but those are intentionally not exposed here.

## Integration Points

Display bring-up code includes this header to disable legacy VGA before enabling KMS-managed planes. Driver load/unload paths use the register/unregister functions for VGA arbitration. Any code that must inspect legacy VGA state can use `intel_vga_read()` without knowing whether the platform needs IO ports or MMIO.

## Risks

The declaration of `intel_vga_reset_io_mem()` without a definition in the listed source subset is a build/linkage risk unless another allowed translation unit provides it. Callers also need to respect access context because the implementation may use port IO or VGA arbiter locks. Misusing `intel_vga_read()` without first arranging decode access can read invalid `0xff` values on some multi-GPU systems.

## Test/Build Signals

Build should verify every declaration resolves to a definition in the full driver link. Runtime signals include successful driver load/unload with VGA arbiter registration, disabled VGA plane state after initialization, and correct behavior on both integrated and discrete Intel GPUs.
