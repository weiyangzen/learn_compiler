# Research: sources/linux/drivers/mfd/wm8350-regmap.c

## Purpose
This file defines the WM8350 regmap access policy. It centralizes per-register readable, writable, volatile, and precious status so the bus/core code can use generic regmap safely.

## Important APIs/data structures
`struct wm8350_reg_access` stores bit masks for readable, writable, and volatile bits for each register. `wm8350_reg_io_map[]` is a 256-entry-style table covering reset/ID, power management, RTC, interrupts, clock/FLL, audio, GPIO, digitizer/AUXADC, comparators, charger, current sinks, regulators, security, status, and reserved locations. Callback functions are `wm8350_readable()`, `wm8350_writeable()`, `wm8350_volatile()`, and `wm8350_precious()`. The exported `wm8350_regmap` config uses 8-bit register addresses, 16-bit values, `REGCACHE_MAPLE`, max register `WM8350_MAX_REGISTER`, and these callbacks.

## Control flow
When a WM8350 I2C client creates its regmap, regmap stores this configuration. Every read/write/cache decision can invoke the callbacks. Readable and volatile callbacks return the corresponding table mask value as a boolean. The writable callback also checks `wm8350->unlocked`; while locked, GPIO function select registers and battery charger control registers are made unwritable even if their table masks allow writes. Precious callback marks interrupt status registers as clear-on-read or otherwise sensitive, preventing unsafe debug/cache reads.

## Dependencies
The file depends on `linux/mfd/wm8350/core.h` for register constants, `struct wm8350`, and `WM8350_MAX_REGISTER`. It depends on the core lock/unlock helpers maintaining `wm8350->unlocked` accurately before protected writes.

## Integration points
`wm8350-i2c.c` passes `wm8350_regmap` to `devm_regmap_init_i2c()`. All core and child driver register access flows through this policy when using regmap. The GPIO helper and charger-related code integrate with the dynamic writable callback by unlocking before writing protected registers.

## Risks
The table is hardware-contract data; a wrong mask can block valid child-driver access or permit writes to reserved/unsafe bits. The callbacks index `wm8350_reg_io_map[reg]` directly, so regmap must not call them with a register beyond the table/max range. The readable/writable/volatile callbacks collapse bit masks to booleans, so they do not enforce per-bit masking by themselves; callers still need correct update masks. The protected writable behavior depends on software state and can fail if code writes protected registers without the core unlock path.

## Test/build signals
Build coverage requires WM8350 core and the I2C wrapper. Runtime signals include successful regmap initialization, successful chip ID reads, expected failure for locked protected writes, successful writes after unlock, and no regmap warnings for registers used by codec/GPIO/PMIC/RTC children. Interrupt status reads should remain precious to avoid accidental status clearing through debug paths.
