# Research: sources/linux/include/linux/blk-cgroup.h

## Purpose
`blk-cgroup.h` exposes the common block I/O cgroup interface used by block throttling, writeback association, congestion checks, and Fibre Channel application-id tagging. It is a small compatibility surface that compiles to stubs when block cgroups are disabled.

## Important APIs/Data Structures
- Constant: `FC_APPID_LEN` defines the maximum FC application-id length.
- Cgroup root: `blkcg_root_css` when `CONFIG_BLK_CGROUP` is enabled, or an error pointer stub otherwise.
- Throttling and status: `blkcg_schedule_throttle()`, `blkcg_maybe_throttle_current()`, `blk_cgroup_congested()`.
- Lifetime hooks: `blkcg_pin_online()` and `blkcg_unpin_online()`.
- Association helpers: `blkcg_get_cgwb_list()` and `bio_blkcg_css()`.
- FC app-id helpers: `blkcg_set_fc_appid()` and `blkcg_get_fc_appid()`.

## Control Flow
With `CONFIG_BLK_CGROUP`, callers can schedule throttling against a `gendisk`, query cgroup congestion, and derive a cgroup CSS from a `bio`. Without it, the inline stubs return no congestion and no CSS, allowing callers to compile while skipping policy work. FC app-id entry points remain declared outside the conditional.

## Dependencies
The header uses `linux/types.h` and forward declarations for `bio`, `cgroup_subsys_state`, and `gendisk`. The real implementations depend on the cgroup and block layers outside this header.

## Integration Points
`struct bio` in `blk_types.h` carries cgroup fields under `CONFIG_BLK_CGROUP`, and `blkdev.h` request queues include block-cgroup policy fields under the same configuration. Filesystems and block drivers use these helpers indirectly through bio submission, writeback, and throttling paths.

## Risks
Callers must tolerate the disabled-cgroup stubs and avoid dereferencing `blkcg_root_css` unless the configuration guarantees a real CSS. App-id lengths need validation against `FC_APPID_LEN`. Throttle calls are policy-sensitive and can affect latency if invoked in the wrong path.

## Test/Build Signals
Build both with and without `CONFIG_BLK_CGROUP`. Runtime signals include correct throttling behavior under blkio/io controllers, no NULL CSS dereferences in disabled builds, and expected FC app-id propagation on systems that support it.
