# Research: sources/linux/drivers/watchdog/geodewdt.c

## Purpose
This file implements a legacy watchdog miscdevice for AMD Geode GX/LX systems using a CS5535/CS5536 MFGPT timer configured to reset on comparator 2.

## Important APIs/data structures
Global state tracks the platform device, open/orphan flags, allocated `struct cs5535_mfgpt_timer`, timeout, and magic-close state. The main hardware helpers are `geodewdt_ping`, `geodewdt_disable`, and `geodewdt_set_heartbeat`. File operations implement write, ioctl, open, and release.

## Control flow
Module init creates a simple platform device and probes the platform driver. Probe allocates an MFGPT timer, configures scale/setup, enables reset on comparator 2, writes the initial comparator value, and registers `/dev/watchdog`. Open enforces single-open, manages module reference/orphan state, and pings. Write scans for `V` when nowayout is false and pings. Ioctl supports standard watchdog operations including timeout update. Release disables only on safe close; otherwise it pings and marks the device orphaned.

## Dependencies
The driver depends on CS5535 MFGPT APIs, platform devices, miscdevice/watchdog ioctl ABI, reboot/platform shutdown support, and user-copy helpers.

## Integration points
It registers directly on `WATCHDOG_MINOR`. The platform shutdown hook disables the watchdog during orderly shutdown.

## Risks
The orphan/module-reference logic is subtle and differs from watchdog core behavior. Timeout range is limited to 1-131 seconds. Failure to allocate an MFGPT timer prevents operation; there is no fallback.

## Test/build signals
Build requires CS5535 support. Runtime tests should cover MFGPT allocation failure, timeout bounds, magic close and unexpected close, orphan reopen, shutdown disable, and ioctl keepalive/setoptions.
