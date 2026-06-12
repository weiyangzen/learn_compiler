# Research: sources/linux/drivers/block/aoe/aoe.h

## Purpose
This header defines the AoE wire protocol structures, per-device/per-target runtime state, constants, flags, and cross-file function prototypes for the entire AoE driver stack.

## Important APIs/Data Structures
- Protocol headers:
  - `struct aoe_hdr`
  - `struct aoe_atahdr`
  - `struct aoe_cfghdr`
- Runtime state:
  - `struct buf`: tracks an in-flight bio/request fragment.
  - `struct frame`: one AoE protocol transaction plus timing and skb ownership.
  - `struct aoeif`: per-network-interface state for a target.
  - `struct aoetgt`: per-MAC target state including congestion window, taint, and frame pools.
  - `struct aoedev`: top-level exposed AoE disk/device state.
  - `struct ktstate`: helper for AoE worker kthreads.
- Constants and flags:
  - protocol command IDs `AOECMD_ATA`, `AOECMD_CFG`
  - device flags `DEVFL_*`
  - frame flags `FFL_PROBE`
  - queueing and timing constants like `DEFAULTBCNT`, `NAOEIFS`, `NFACTIVE`, `TIMERTICK`, `RTTAVG_INIT`
- Cross-module prototypes for `aoeblk`, `aoechr`, `aoecmd`, `aoedev`, and `aoenet`.

## Control Flow
- No executable logic here, but the layout directly shapes runtime control flow:
  - `aoeblk.c` queues requests into `struct aoedev`.
  - `aoecmd.c` fragments requests into `struct frame` objects targeted at `struct aoetgt`.
  - `aoenet.c` transmits and receives `struct aoe_hdr` packets.
  - `aoedev.c` manages lifetime of `struct aoedev` and `struct aoetgt`.
  - `aoechr.c` exposes control and error-reporting interfaces around the same data.

## Dependencies
- Linux block layer, network stack, `blk-mq`, sk_buff, and workqueue types.
- Shared inclusion by all AoE implementation files.

## Integration Points
- Every AoE C file in this directory includes it.
- The structures defined here are the stable internal ABI between submodules of the AoE driver.

## Risks
- Because many files mutate shared structures directly, field semantics are tightly coupled; changes here require coordinated updates across the entire AoE stack.
- The header encodes both protocol layout and mutable kernel object state, increasing the blast radius of any change.

## Test/Build Signals
- Build signal is universal inclusion across the AoE driver.
- Runtime signal is indirect: correct packet parsing, request lifecycle management, and block-device exposure all depend on these layouts remaining consistent.
