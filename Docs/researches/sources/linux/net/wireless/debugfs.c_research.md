# Research: sources/linux/net/wireless/debugfs.c

## Purpose
Creates cfg80211 debugfs entries for registered wiphys and provides helper wrappers that execute debugfs read/write handlers while holding the wiphy lock through cfg80211's wiphy work mechanism.

## Important APIs/Data Structures
`cfg80211_debugfs_rdev_add()` creates read-only files for thresholds and HT40 allowance maps. `wiphy_locked_debugfs_read()` and `wiphy_locked_debugfs_write()` are exported GPL helpers. Internal work wrappers `struct debugfs_read_work` and `struct debugfs_write_work` carry handler callbacks, buffers, completion state, and file-specific data.

## Control Flow
Read-only macros generate file operations that format wiphy or radio config fields. `ht40allow_map_read()` allocates a page buffer and prints per-channel HT40 flags for each band. Locked read/write helpers zero or populate buffers, initialize a `wiphy_work`, queue it, install debugfs cancellation handling, wait for completion, and then return data to userspace or the handler status. Cancellation cancels queued wiphy work and completes the waiter.

## Dependencies
Depends on debugfs APIs, cfg80211 core work helpers, `simple_read_from_buffer()`, user copy helpers, and wiphy/radio configuration fields. It is compiled only with `CONFIG_CFG80211_DEBUGFS`.

## Integration Points
Called from `wiphy_register()` after the per-wiphy debugfs directory and optional radio directories are created. Exported locked helpers allow other wireless components or drivers to expose debugfs files while serializing access through wiphy locking.

## Risks
`ht40allow_map_read()` uses a fixed page-sized buffer; large channel lists can truncate output through scnprintf accumulation. Locked helpers use stack-allocated work objects and wait synchronously, so completion/cancellation correctness is critical. Write helper rejects `count >= bufsize` to guarantee NUL termination, which callers must size correctly.

## Test/Build Signals
Build with `CONFIG_CFG80211_DEBUGFS=y`. Runtime checks should inspect debugfs entries per wiphy/radio, read HT40 maps on devices with many bands, exercise locked read/write handlers, and close debugfs files during pending work to test cancellation.
