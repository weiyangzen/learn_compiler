# Research: sources/linux/drivers/block/aoe/aoedev.c

## Purpose
This file manages the global AoE device list and device lifetime. It allocates `struct aoedev` instances on demand, assigns Linux minors, flushes or tears down devices, frees targets and skb pools, and provides the reference-counted lookup routine used across the AoE stack.

## Important APIs/Data Structures
- Device registry: `static struct aoedev *devlist`, protected by `devlist_lock`.
- Minor allocator state: `used_minors` bitmap plus `minor_get_*` and `minor_free`.
- `struct aoedev *aoedev_by_aoeaddr(ulong maj, int min, int do_alloc)`: lookup-or-create entry point.
- Teardown helpers: `aoedev_downdev`, `freedev`, `flush`, `aoedev_flush`, `aoedev_exit`.
- Resource cleanup helpers: `freetgt`, `skbpoolfree`, `skbfree`, `aoedev_put`.

## Control Flow
- `aoedev_by_aoeaddr()` is the central lookup path. It scans `devlist` for `aoemajor/aoeminor`, increments a device reference if found and not being killed, or allocates a new `aoedev` plus initial target pointer array if `do_alloc` is requested.
- New devices initialize their request list, retransmit hash buckets, timer, RTT defaults, and background work item `aoecmd_sleepwork`.
- `aoedev_downdev()` marks the device down, fails active and deferred frames, resets target congestion state, fails the in-process request/bios, ends queued block requests, freezes/quiesces the block queue for fast failure, and zeroes disk capacity.
- `flush()` performs a three-pass shutdown:
  1. Decide which devices to kill and call `aoedev_downdev()`.
  2. Call `freedev()` on devices marked `DEVFL_TKILL`.
  3. Remove fully freed devices from `devlist` and release memory.
- `freedev()` deletes timers, removes gendisks, frees tag sets, destroys targets, skb pools, buf pools, and minor allocations, then marks the device as freed.

## Dependencies
- AoE request/target/frame definitions from `aoe.h`.
- `aoecmd.c` hooks such as `aoecmd_wreset`, `aoecmd_sleepwork`, and `aoe_failbuf`.
- `aoeblk.c` teardown assumptions around gendisk/tag-set ownership.

## Integration Points
- `aoecmd_cfg_rsp()` uses `aoedev_by_aoeaddr(..., do_alloc=1)` to create devices from discovery replies.
- `aoechr.c` uses `aoedev_flush()` and `aoedev_by_aoeaddr()` for control operations.
- `aoemain.c` initializes and tears the device layer down around the rest of the AoE subsystem.

## Risks
- Lifetime management is distributed: references can be held by lookup callers, queued completions, in-flight frames, and block queues. Incorrect ref accounting would cause leaks or use-after-free.
- Device flush/kill decisions intentionally skip open, referenced, or still-initializing devices unless explicitly exiting or targeted by user request; this makes behavior safe but nontrivial to reason about.
- The shutdown path has to coordinate with request execution, timers, and workqueues, so ordering bugs would be expensive.

## Test/Build Signals
- Module parameter `aoe_dyndevs` controls static versus dynamic minor assignment and is externally observable.
- Runtime correctness shows up as stable device numbering, successful explicit flushes, clean device removal, and no residual requests after a target disappears.
