# Research: sources/linux/drivers/gpu/vga/Kconfig

## Purpose

This Kconfig file defines `VGA_SWITCHEROO`, the hybrid graphics GPU switching subsystem for laptops.

## Important APIs/Data Structures

- `config VGA_SWITCHEROO` is a boolean option named "Laptop Hybrid Graphics - GPU switching support".
- It depends on `X86`, `ACPI`, `PCI`, and framebuffer-console compatibility.
- It selects `VGA_ARB`.
- The help text describes muxed hybrid graphics switching for older laptops.

## Control Flow

- Kernel configuration decides whether `vga_switcheroo.o` is built.
- Selecting the option also brings in VGA arbitration support.

## Dependencies

- Platform dependencies: x86, ACPI, PCI.
- Display dependencies: framebuffer console disabled or framebuffer support enabled.
- Build integration in `drivers/gpu/vga/Makefile`.

## Integration Points

- DRM and audio drivers for hybrid graphics laptops use the exported switcheroo APIs when this option is enabled.
- Mux handlers such as platform-specific gmux logic depend on this subsystem.

## Risks

- The option is not available outside the declared platform/display constraints.
- Users may expect modern muxless PRIME behavior from this option, but the help text focuses on muxed switching.

## Test/Build Signals

- Enabling `CONFIG_VGA_SWITCHEROO` should build `vga_switcheroo.o` and select VGA arbitration.
- Driver link errors around switcheroo symbols indicate config dependency mismatches.
