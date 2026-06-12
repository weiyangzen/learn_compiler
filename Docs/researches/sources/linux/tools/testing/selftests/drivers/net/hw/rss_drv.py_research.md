# Research: sources/linux/tools/testing/selftests/drivers/net/hw/rss_drv.py

## Purpose
This file tests driver-specific RSS indirection table behavior, especially table sizing and safe resizing during channel-count changes. It applies the same checks to the main RSS context and, where supported, an additional RSS context.

## Important APIs and Data Structures
The test uses `EthtoolFamily.channels_get()` and `rss_create_act()` / `rss_delete_act()` plus command-line `ethtool -L`, `-X`, and `-x`. Variants distinguish `main` from `ctx`. Key concepts are dynamic indirection table size, user-provided table size, periodic table patterns, and nonperiodic tables that cannot be folded.

## Control Flow
Each variant discovers maximum combined channels and skips devices without enough queues. `indir_size_4x()` asserts the table has at least four entries per queue. Resize cases first confirm that the device dynamically changes table size, then test that periodic tables fold and unfold exactly, shrinking below user size is rejected, nonperiodic tables block channel reduction, and failed resize attempts do not corrupt the table or channel count.

## Dependencies
The test depends on ethtool RSS support, configurable combined channel counts, and optional additional RSS context support for `ctx` variants. It uses `NetDrvEnv`, so no remote traffic endpoint is required.

## Integration Points
It targets driver RSS table management during `ethtool -L` channel changes and validates netlink-provided indirection table semantics across the driver and ethtool core.

## Risks
The test assumes dynamic table-size drivers should preserve periodic patterns exactly. Drivers with fixed-size tables are skipped for resize-specific cases. Cleanup restores channel count and main-context RSS defaults where needed, but context-specific state depends on deferred deletion.

## Test and Build Signals
Success is based on exact table lengths, exact repeated patterns after fold/unfold, expected `CmdExitFailure` for invalid reductions, and unchanged state after failed operations. Skip signals include insufficient channels, fixed table size, and lack of additional RSS context support.
