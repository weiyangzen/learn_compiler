# Research: sources/linux/drivers/watchdog/sa1100_wdt.c

## Purpose
This legacy miscdevice driver exposes the SA1100/PXA2xx OS timer channel 3 watchdog. The watchdog cannot be disabled once enabled on the target hardware, so close never actually stops the timer.

## Important APIs/Data Structures
- Global `reg_base`, `oscr_freq`, `pre_margin`, `boot_status`, and `sa1100wdt_users` hold singleton state.
- OS timer registers `OSMR3`, `OSCR`, `OSSR`, `OWER`, and `OIER` are used to arm channel 3 watchdog reset.
- `sa1100_wr()`/`sa1100_rd()` wrap relaxed MMIO access.
- `sa1100dog_fops` implements `/dev/watchdog` operations and classic watchdog ioctls.

## Control Flow
Probe maps the OS timer MMIO resource, obtains and enables clock `OSTIMER0`, records frequency, reads platform data for bootstatus, computes the initial margin, and registers the miscdevice. Opening enforces single-open, programs OSMR3 to current OSCR plus margin, clears match status, enables watchdog match, and enables channel 3 interrupt. Writes and keepalive ioctls refresh OSMR3. Set-timeout validates that `oscr_freq * seconds` fits 32 bits, updates `pre_margin`, and refreshes. Release logs that the timer will not stop and clears the open bit.

## Dependencies
- Platform device named `sa1100_wdt` with MMIO resource.
- Clock named `OSTIMER0`.
- Miscdevice watchdog ABI.
- Optional platform data indicating watchdog reset bootstatus.

## Integration Points
The driver registers `/dev/watchdog` directly rather than using watchdog core. It maps the hardware watchdog onto OS timer channel 3 and reports `WDIOF_CARDRESET` when platform data indicates it.

## Risks
- Hardware cannot be disabled, and the driver explicitly leaves it running on close.
- Global singleton state prevents multiple instances.
- Timeout is limited by 32-bit OS timer match arithmetic.
- Clock acquisition uses `clk_get(NULL, "OSTIMER0")`, so it depends on platform-global clock naming.

## Test/Build Signals
Build requires SA1100/PXA platform support, clk, MMIO, miscdevice, and watchdog headers. Runtime tests should cover open exclusion, timeout range validation, OSMR3 refresh, bootstatus from platform data, and behavior after userspace closes the device.
