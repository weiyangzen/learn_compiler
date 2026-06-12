# Research: sources/linux/drivers/macintosh/ans-lcd.c

## Purpose
`ans-lcd.c` implements the `/dev/anslcd` misc character device for the front-panel LCD on Apple Network Servers. It maps the fixed LCD controller address, exposes write and ioctl paths, and writes a boot-time Linux welcome logo after probing for the expected Open Firmware `lcd` node under `gc`.

## Important APIs/Data Structures
- `anslcd_fops` supplies `.write`, `.unlocked_ioctl`, `.open`, and default seek operations for the misc device.
- `anslcd_dev` registers minor `LCD_MINOR` with the name `anslcd`.
- `anslcd_write_byte_ctrl()` and `anslcd_write_byte_data()` are the low-level MMIO writers using `out_8()` plus controller timing delays.
- `anslcd_short_delay` and `anslcd_long_delay` are tunable via ioctl and guarded by `anslcd_mutex`.
- `anslcd_ptr` is the `ioremap()` result for `ANSLCD_ADDR`.

## Control Flow
Module init validates the device tree location, maps `0xf301c000`, registers the misc device, initializes the LCD controller, and streams the 80-byte logo. User writes copy one byte at a time from userspace and send it to the LCD data register. Ioctls clear the display, send a NUL-terminated userspace control-byte sequence, or change timing delays with `CAP_SYS_ADMIN`.

## Dependencies
The driver depends on OF discovery, PowerPC MMIO helpers, misc device registration, userspace copy helpers, and the ioctl command values from `ans-lcd.h`. It assumes the Apple Network Server memory map and LCD command timing.

## Integration Points
The primary user-visible integration is `/dev/anslcd`. Kernel integration is minimal: `module_init`/`module_exit`, misc char-device registration, and OF node validation. The matching header gives userspace and in-tree callers the ioctl numbers.

## Risks
`__get_user()` return values are ignored in both write and `ANSLCD_SENDCTRL`, so a fault after `access_ok()` may silently write stale bytes. `ANSLCD_SENDCTRL` trusts userspace to eventually provide a zero byte. The controller base address is hard-coded, and `ioremap()` failure is not checked before `misc_register()`.

## Test/Build Signals
Build coverage comes from compiling the Macintosh drivers with this module enabled. Runtime signals include successful `misc_register`, visible `/dev/anslcd`, no oops on init, and LCD response to clear/write/ioctl delay changes on Apple Network Server hardware.
