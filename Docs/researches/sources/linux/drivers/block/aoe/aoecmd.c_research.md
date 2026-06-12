# Research: sources/linux/drivers/block/aoe/aoecmd.c

## Purpose
This file is the AoE protocol engine. It fragments block requests into AoE ATA frames, selects targets and interfaces, transmits commands, handles retransmission and congestion control, processes config and ATA responses, creates devices after identify, and offloads response completion to per-CPU kthreads.

## Important APIs/Data Structures
- Request/packet constructors: `newframe`, `ata_rw_frameinit`, `aoecmd_ata_rw`, `aoecmd_cfg_pkts`, `aoecmd_ata_id`.
- Retransmit/timing machinery: `rexmit_timer`, `rexmit_deferred`, `resend`, `rto`, `calc_rttavg`, `scorn`, `probe`.
- Response handlers: `aoecmd_ata_rsp`, `aoecmd_cfg_rsp`, `ktiocomplete`, `ktcomplete`.
- Device lifecycle hooks: `ataid_complete`, `aoecmd_sleepwork`, `aoecmd_cleanslate`, `aoecmd_wreset`, `aoe_failbuf`, `aoe_end_request`.
- Kthread infrastructure: `struct iocq_ktio`, `ktio`, `aoe_ktstart`, `aoe_ktstop`, `aoe_flush_iocq`.
- Core runtime structures are `struct aoedev`, `struct aoetgt`, `struct frame`, and `struct buf`.

## Control Flow
- `aoecmd_init()` allocates an empty page for probe payloads, sizes per-CPU completion queues from `num_online_cpus()`, initializes kthread metadata, and starts the primary completion thread.
- Request submission begins when `aoeblk_queue_rq()` appends a request to `d->rq_list` and calls `aoecmd_work(d)`.
- `aoecmd_work()` first retransmits any deferred frames that can now run, then loops `aoecmd_ata_rw()`:
  1. Pull a `struct buf` from the current request via `nextbuf()`.
  2. Choose or allocate a target/frame with `newframe()`.
  3. Slice the bio to at most `d->maxbcnt`.
  4. Fill AoE/ATA headers, attach payload pages for writes, hash the frame into active tracking buckets, clone the skb, and hand it to `aoenet_xmit()`.
- ATA responses enter through `aoecmd_ata_rsp()`, which finds the matching active or deferred frame by tag, updates RTT estimates, decrements target outstanding counts, potentially kicks more work, and defers completion to a kthread queue with `ktcomplete()`.
- Kthread completion runs `ktiocomplete()`, which validates ATA status, copies read payload back into bios, handles ATA identify by calling `ataid_complete()`, redeems target taint on success, frees frames, and closes out `struct buf` / block requests.
- `ataid_complete()` is the bridge from protocol to block-device exposure: it parses capacity/geometry/identify strings, updates `d->ssize`, and schedules `aoecmd_sleepwork()` to allocate or resize the gendisk.
- Retransmit logic lives in `rexmit_timer()`: expired active frames are moved to deferred state, targets are “scorned” when they lag, dead devices are failed after `aoe_deadsecs`, and deferred frames are resent or reassigned across targets/interfaces when possible.
- Config discovery is separate: `aoecmd_cfg()` broadcasts config packets, `aoecmd_cfg_rsp()` creates or updates `aoedev`/`aoetgt` state from responses, computes per-interface payload sizes from MTU, and issues ATA identify when the device is not already open.

## Dependencies
- Linux ATA definitions, block layer, sk_buffs, workqueues, kthreads, networking namespace iteration, and page APIs.
- `aoeblk.c` for gendisk allocation.
- `aoedev.c` for device lookup and teardown.
- `aoenet.c` for actual packet transmit.
- `aoechr.c` for error reporting to userspace.

## Integration Points
- It is the central coordinator between `aoeblk`, `aoedev`, `aoenet`, and `aoechr`.
- `aoemain.c` initializes and tears it down.
- Discovery/control-plane paths from `aoechr.c` call `aoecmd_cfg()`, `aoecmd_cleanslate()`, and `aoecmd_ata_id()`.

## Risks
- The file is concurrency-heavy: device spinlocks, per-CPU completion queues, timers, workqueues, mempools, skb refcount reuse, and asynchronous request completion all interact.
- Congestion control and target tainting are heuristic; mis-tuned or buggy logic can starve good targets, over-penalize interfaces, or keep devices in `KICKME` state.
- Request completion crosses several stages (`buf`, `frame`, `request`, kthread completion). Reference mismatches can leak AoE devices or complete requests incorrectly.
- Several behaviors are intentionally tolerant rather than strict, such as unexpected-response handling and config-driven target growth, which can hide edge-case protocol issues.

## Test/Build Signals
- Build coverage comes from inclusion in `aoe.o`.
- Runtime signals include device discovery logs, identify/capacity announcements, retransmit/error messages routed through `/dev/etherd/err`, and stable request completion under packet loss.
- Module parameters `aoe_deadsecs` and `aoe_maxout` provide observable tuning levers for timeout and outstanding-frame behavior.
