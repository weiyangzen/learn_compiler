# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00debug.c

## Purpose
`rt2x00debug.c` implements the rt2x00 debugfs interface. It exposes driver/chip metadata, state/capability flags, hardware restart trigger, register offset/value files, queue statistics, crypto statistics, and a single-reader frame dump stream for RX/TX/TXDONE frames.

## Important APIs/Data Structures
Internal structures include `struct rt2x00debug_crypto` and `struct rt2x00debug_intf`. Public functions are `rt2x00debug_update_crypto()`, `rt2x00debug_dump_frame()`, `rt2x00debug_register()`, and `rt2x00debug_deregister()`. Macro-generated file operations implement read/write access for CSR, EEPROM, BBP, RF, and RFCSR register spaces described by `struct rt2x00debug`.

## Control Flow
Registration allocates a debug interface, creates a per-driver directory under the wiphy debugfs directory, emits static driver/chipset blobs, creates state flag and restart files, builds register files for supported callbacks, creates queue dump/stat files, initializes the frame dump queue/waitqueue, and optionally creates crypto stats. Frame dumping checks whether the dump file is open, copies dump header, descriptor, and frame data into a new skb, queues it, and wakes readers. Queue dump read blocks until one dumped skb is available. Deregistration purges pending dump frames, removes debugfs recursively, frees blobs and the interface.

## Dependencies
The file depends on Linux debugfs, poll, waitqueues, skb queues, userspace copy helpers, module references, and local dump/debug/queue descriptors. Crypto stats are compiled only with `CONFIG_RT2X00_LIB_CRYPTO`.

## Integration Points
Drivers provide `struct rt2x00debug` through `rt2x00_ops.debugfs`. TX/RX paths call `rt2x00debug_dump_frame()` and RX crypto paths call `rt2x00debug_update_crypto()`. The restart file calls `ieee80211_restart_hw()` for devices advertising restart capability.

## Risks
The frame dump file allows only one reader and queues up to a small bounded backlog; high traffic can drop debug frames. Register writes from debugfs can alter hardware state and are intentionally powerful. File open holds module references, so release paths must be correct. Restart is rate-limited with a static timestamp shared across devices.

## Test/Build Signals
Build with `CONFIG_RT2X00_LIB_DEBUGFS`. Runtime signals include debugfs directory creation, readable driver/chipset/state/queue files, register read/write working for supported spaces, dump reads blocking and returning `rt2x00dump_hdr` records, crypto counters updating, and deregistration removing files without use-after-free during device removal or suspend.
