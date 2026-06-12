# Research: sources/linux/drivers/rtc/rtc-rs5c313.c

## Purpose
This platform driver supports the Ricoh RS5C313 RTC, with board-specific bit-banged serial access for SH LANDISK systems and common RTC read/set logic over 4-bit registers. It provides time-only RTC operations and resets invalid oscillator-stop state to a default date.

## Important APIs/data structures
The file uses global low-level port state `scsptr1_data` under `CONFIG_SH_LANDISK`. Board-specific helpers initialize serial pins, bit-bang write/read bytes, and control chip enable. Common helpers `rs5c313_read_reg()` and `rs5c313_write_reg()` implement register access commands. `rs5c313_rtc_ops` provides read/set time.

## Control flow
Probe initializes ports, checks the XSTP bit, possibly clears interval/adjust state and sets time to January 1, 2000, then registers the RTC. Time read raises CE, initializes 24-hour control, waits until adjustment busy clears, reads paired low/high decimal nibbles for each field, converts BCD, applies a 70-year pivot, reads weekday, and lowers CE. Time set follows the same busy-wait setup, writes BCD low/high nibbles for each field, and lowers CE.

## Dependencies
The driver depends on platform devices, RTC core, BCD helpers, delay helpers, raw I/O, and SH LANDISK-specific register definitions for the actual serial transport. Without the board-specific section, the common register helpers require the low-level functions/macros to exist.

## Integration points
The platform driver name and alias are `rs5c313`. On LANDISK, it integrates directly with SH serial control/status registers and a board-specific CE port. The RTC core sees time-only operations through `devm_rtc_device_register()`.

## Risks
The low-level transport is board-specific and uses globals rather than a private per-device structure. Busy-wait loops time out after 100 iterations, but set_time passes `NULL` as `dev` from the XSTP recovery path if a nested timeout were to log. XSTP recovery resets the clock unconditionally to a fixed date. There is no locking around CE/register access.

## Test/build signals
Build coverage is tied to the relevant architecture/board configuration. Runtime signals include successful port initialization, XSTP detection and reset message, read/set time round trips, busy-wait timeout behavior, and correct 24-hour control register setup.
