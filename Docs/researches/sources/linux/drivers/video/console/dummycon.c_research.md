# Research: sources/linux/drivers/video/console/dummycon.c

## Purpose
This file implements the dummy console driver used when no real text console is available or while waiting for framebuffer console takeover. It supplies minimal `consw` callbacks and optional deferred-takeover notification.

## Important APIs and Data Structures
The exported object is `const struct consw dummy_con`. When `CONFIG_FRAMEBUFFER_CONSOLE_DEFERRED_TAKEOVER` is enabled, the file maintains `dummycon_output_nh` and `dummycon_putc_called`, and exports `dummycon_register_output_notifier()` / `dummycon_unregister_output_notifier()`.

Console dimensions come from either Footbridge VGA screen info or `CONFIG_DUMMY_CONSOLE_COLUMNS` and `CONFIG_DUMMY_CONSOLE_ROWS`.

## Control Flow
`dummycon_startup()` returns a fixed name. `dummycon_init()` marks color support and sets or resizes the virtual console dimensions. Most drawing callbacks are no-ops.

With deferred takeover enabled, `dummycon_putc()` and `dummycon_putcs()` mark that non-erase output occurred and call the raw notifier chain. Blank and switch return true to force redraw so deferred consoles can notice output that happened while blanked or switched away.

## Dependencies
The driver depends on the console/VT core, screen info for some architectures, notifier APIs in deferred mode, and module export support. It is compiled through `CONFIG_DUMMY_CONSOLE`.

## Integration Points
`dummy_con` is used as the fallback `conswitchp` and as the initial console before fbcon or hardware consoles take over. Deferred takeover support lets framebuffer console avoid replacing firmware contents until real text output appears.

## Risks
Because drawing callbacks are mostly no-ops, any code assuming visible output from dummycon will be disappointed by design. Deferred takeover assumes callers hold `console_lock()` and emits `WARN_CONSOLE_UNLOCKED()` if not. Erase-only `putcs` calls are intentionally ignored before first output, which affects takeover timing.

## Test and Build Signals
Build with and without `CONFIG_FRAMEBUFFER_CONSOLE_DEFERRED_TAKEOVER`, and with architecture-specific dimension defaults. Runtime tests should verify dummy dimensions, notifier firing on first non-erase output, no notifier on erase-only writes, and fbcon deferred takeover behavior.
