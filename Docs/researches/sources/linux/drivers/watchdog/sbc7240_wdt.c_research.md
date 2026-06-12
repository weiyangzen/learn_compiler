# Research: sources/linux/drivers/watchdog/sbc7240_wdt.c

## Purpose
This legacy miscdevice driver supports the iEi EPIC Nano 7240 SBC watchdog. It controls the watchdog with fixed I/O ports for enable, disable, and timeout programming.

## Important APIs/Data Structures
- Ports: enable/set-timeout `0x443`, disable `0x043`.
- `wdt_status` bit flags track open, enabled, and magic-close state.
- `wdt_set_timeout()`, `wdt_enable()`, `wdt_disable()`, and `wdt_keepalive()` perform port I/O.
- `wdt_fops` implements `/dev/watchdog` operations.
- `wdt_notifier` disables watchdog on system halt/down.

## Control Flow
Module init reserves the enable port, validates timeout, programs timeout, disables the watchdog, registers a reboot notifier, and registers `/dev/watchdog`. Open enforces single-open and enables the watchdog. Writes scan for magic `V` when `nowayout` is false and ping by reading the enable port. Close disables when magic close was seen or when `nowayout` is false; otherwise it pings and leaves running. Ioctls implement support/status, enable/disable, keepalive, and set/get timeout.

## Dependencies
- Fixed I/O ports on the target SBC.
- Miscdevice watchdog ABI and reboot notifier.
- I/O port access helpers.

## Integration Points
The driver is module-init based rather than platform probed. It exposes `/dev/watchdog` and uses a reboot notifier for clean shutdown. The disable port is intentionally not reserved because it overlaps the system timer port.

## Risks
- No hardware probing; loading on the wrong system can touch unrelated I/O ports.
- The disable port `0x043` is unreserved by design, creating unavoidable resource ownership ambiguity.
- `nowayout` parameter description says "Disable watchdog when closing device file," which is the inverse of normal nowayout wording.
- Timeout granularity and max are limited to the one-byte board register.

## Test/Build Signals
Build requires x86-style I/O port support, miscdevice, notifier, and watchdog headers. Runtime tests should verify port reservation, timeout programming 1..255 seconds, magic-close and nowayout behavior, `WDIOC_SETOPTIONS`, and reboot notifier cleanup.
