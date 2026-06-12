# Research: sources/linux/drivers/auxdisplay/arm-charlcd.c

## Purpose

`arm-charlcd.c` is a small platform driver for the character LCD block found on some ARM reference boards. It speaks to an HD44780-compatible LCD through a custom on-chip controller, initializes the display in 4-bit mode, prints boot text, and manages a simple suspend/resume power policy.

## Important APIs And Data Structures

- `struct charlcd` stores the device pointer, MMIO base, optional IRQ, completion object, and delayed init work item.
- Low-level LCD helpers include `charlcd_4bit_command()`, `charlcd_4bit_char()`, `charlcd_4bit_print()`, and `charlcd_4bit_init()`.
- Busy/ready handling is split across `charlcd_interrupt()`, `charlcd_wait_complete_irq()`, `charlcd_4bit_read_char()`, `charlcd_4bit_read_bf()`, and `charlcd_4bit_wait_busy()`, supporting either IRQ-based or polling-based completion.
- `charlcd_probe()` maps the resource, requests the optional IRQ, stores driver data, and schedules delayed initialization work.
- PM hooks `charlcd_suspend()` and `charlcd_resume()` turn the LCD display off and back on.

## Control Flow

1. `charlcd_probe()` allocates the private structure, maps the controller registers, optionally requests an IRQ, saves driver data, and schedules `charlcd_init_work()`.
2. `charlcd_init_work()` calls `charlcd_4bit_init()`, which runs the HD44780 initialization sequence, switches the display to 4-bit/two-line mode, clears the display, homes the cursor, and prints `ARM Linux` plus `UTS_RELEASE`.
3. Each command or character write goes through `charlcd_4bit_command()` or `charlcd_4bit_char()`, which emit high nibble then low nibble and then wait for the busy flag to clear.
4. Busy-flag reading prefers IRQ completion when an interrupt is available; otherwise it polls `CHAR_RAW` for valid data.
5. Suspend and resume only toggle display visibility rather than re-running full hardware initialization.

## Dependencies

- Depends on platform-driver infrastructure, delayed work, completions, optional IRQ delivery, and MMIO polling helpers.
- Uses `generated/utsrelease.h` to print the running kernel version on the second line.
- Matched via device tree using `compatible = "arm,versatile-lcd"`.

## Integration Points

- Integrates directly with platform firmware/device tree rather than the generic `charlcd` core used by some other drivers in this directory.
- The driver is built-in only through `builtin_platform_driver_probe`, matching its role as an early board-specific display.
- PM hooks connect to generic device suspend/resume.

## Risks

- LCD timing is enforced with a mix of udelays, msleeps, and optional IRQ waits; changing those timings can break boards without obvious compile-time failures.
- The driver is intentionally board-specific and does not expose a general text API beyond the hard-coded boot message.
- The IRQ path is optional, so both interrupt-driven and polling-driven readiness handling need to remain correct.

## Test/Build Signals

- Built when `CONFIG_ARM_CHARLCD` is enabled, typically on ARM or under `COMPILE_TEST`.
- Runtime evidence includes successful probe on `arm,versatile-lcd`, correct boot text appearing on the LCD, and suspend/resume restoring visibility.
- Good coverage should include one board with the IRQ wired and one case where the driver falls back to polling.
