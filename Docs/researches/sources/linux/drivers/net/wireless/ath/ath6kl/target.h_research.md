# Research: sources/linux/drivers/net/wireless/ath/ath6kl/target.h

## Purpose
`target.h` defines the target-side register addresses, bitfield helpers, host-interest layout, address translation, board-data sizes, and firmware debug-log structures used by ath6kl host code to configure and inspect AR6003/AR6004 firmware.

## Important APIs/Data Structures
- Board-data constants define AR6003 and AR6004 base/extended board-data sizes.
- Register constants cover reset, CPU clock, sleep, LPO calibration, GPIO, interrupt status/enable, counter, window-data, and window-address registers.
- `SM()` and `MS()` are bitfield set/extract macros used for target register programming.
- `struct host_interest` is a packed offset-only mirror of firmware host-interest fields, including firmware options, board-data pointers, UART/refclock settings, mailbox block size, RAM reservation, test script locations, and ABI/version overrides.
- `HI_ITEM(item)` converts a host-interest member into an offset used by BMI/diag helpers.
- `TARG_VTOP()` translates AR6003 virtual target addresses to physical addresses while leaving AR6004 addresses unchanged.
- `struct ath6kl_dbglog_hdr` and `struct ath6kl_dbglog_buf` describe the firmware debug-log ring read by `main.c`.

## Control Flow
This header has no executable control flow, but it drives control flow in other files. During initialization, code computes host-interest addresses from target type plus `HI_ITEM()` offsets, writes option and mailbox fields, and uses board-data constants to split board and extended data. Diagnostic reads/writes use the window register constants. Firmware log extraction follows `ath6kl_dbglog_hdr` to the first `ath6kl_dbglog_buf`, then walks the target ring until it returns to the first buffer.

## Dependencies
The file depends on fixed firmware ABI layout rather than C includes beyond what consumers provide. Its constants are consumed by `init.c`, `main.c`, `sdio.c`, and transport/boot helpers. The packed host-interest structure must match firmware exactly because only offsets are used.

## Integration Points
- `init.c` uses reset, sleep, clock, GPIO, board-data, testscript, mailbox, UART, refclock, and host-interest definitions.
- `main.c` uses debug-log structures and `TARG_VTOP()` to read firmware logs.
- `sdio.c` uses window-data/window-address registers for diagnostic access and interrupt/counter registers for BMI synchronization.
- Firmware bundle metadata can override some hardware table values, but the target offsets and register meanings remain anchored here.

## Risks
Host-interest comments state field positions must remain constant across firmware revisions; reordering or changing field widths breaks firmware communication. `TARG_VTOP()` returns zero for unknown target types, which can turn unsupported hardware into invalid low-address accesses if callers do not reject it first. Board-data size constants control upload bounds. Register names and bitfields are hardware-specific and some are documented as unknown/workaround-oriented.

## Test/Build Signals
Build signals are primarily compile-time use of offsets and constants. Runtime signals include successful BMI writes to host-interest items, correct board-data initialization, firmware ready events after configuration, and readable debug logs. Failure signals include ABI mismatch, target boot failure after host-interest writes, invalid board target address, diagnostic access failures, and firmware logs reporting bad or zero ring addresses.
