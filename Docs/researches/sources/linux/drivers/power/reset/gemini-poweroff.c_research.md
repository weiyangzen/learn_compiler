# Research: sources/linux/drivers/power/reset/gemini-poweroff.c

## Purpose
Implements Cortina Gemini poweroff and power-button handling using memory-mapped power-controller registers.

## Important APIs/Data Structures
The private `struct gemini_powercon` carries device state, mapped registers, and IRQ/GPIO-related data. Important functions are `gemini_powerbutton_interrupt`, `gemini_poweroff`, `gemini_poweroff_probe`, and the built-in `gemini_poweroff_driver`.

## Control Flow
Probe maps the power controller, optionally configures a power-button interrupt/wakeup behavior, and registers a managed `SYS_OFF_MODE_POWER_OFF` handler. The interrupt handles power-button events, while the poweroff handler writes the power-control sequence.

## Dependencies
Depends on OF platform devices, MMIO, interrupts, PM wakeup support, bit operations, and the sys-off poweroff API.

## Integration Points
Built by `POWER_RESET_GEMINI_POWEROFF`; it integrates with Gemini board shutdown and optionally with wakeup/power-button interrupt handling.

## Risks
Power-button IRQ behavior can affect suspend and shutdown paths. Register offsets and bit semantics are platform-specific. A failed sys-off write leaves the system powered.

## Test/Build Signals
Build with `ARCH_GEMINI` or compile-test plus OF and MMIO. Test probe, IRQ handling, wakeup configuration, and actual poweroff on supported boards.
