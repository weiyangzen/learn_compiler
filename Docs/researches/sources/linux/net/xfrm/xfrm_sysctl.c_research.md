# Research: sources/linux/net/xfrm/xfrm_sysctl.c

## Purpose

`xfrm_sysctl.c` initializes and optionally exposes per-network-namespace XFRM sysctl knobs under `net/core`. These knobs control async event timing/sequence thresholds, larval-state packet drop behavior, and ACQUIRE state expiration.

## Important APIs and Data Structures

- `__xfrm_sysctl_init()` sets default per-net values:
  - `sysctl_aevent_etime = XFRM_AE_ETIME`
  - `sysctl_aevent_rseqth = XFRM_AE_SEQT_SIZE`
  - `sysctl_larval_drop = 1`
  - `sysctl_acq_expires = 30`
- `xfrm_table[]` defines the sysctl entries `xfrm_aevent_etime`, `xfrm_aevent_rseqth`, `xfrm_larval_drop`, and `xfrm_acq_expires`.
- `xfrm_sysctl_init()` duplicates the table per netns, wires each entry's `.data` to `net->xfrm`, and registers it with `register_net_sysctl_sz()`.
- `xfrm_sysctl_fini()` unregisters and frees the per-net duplicated table when `CONFIG_SYSCTL` is enabled.

## Control Flow

For all builds, initialization first writes default values into `net->xfrm`. With `CONFIG_SYSCTL`, it then clones `xfrm_table` using `kmemdup()`, fills each cloned entry's `.data` pointer with the corresponding per-net field, hides the table from non-init user namespaces by passing a table size of zero, and registers the table at `net/core`. On registration failure it frees the cloned table and returns `-ENOMEM`. Cleanup retrieves the cloned table through `net->xfrm.sysctl_hdr->ctl_table_arg`, unregisters the sysctl header, and frees the table.

When `CONFIG_SYSCTL` is disabled, `xfrm_sysctl_init()` only sets defaults and returns success; no `xfrm_sysctl_fini()` implementation appears in this file under the `#else`, so callers must rely on the available declarations/build configuration around this source.

## Dependencies

This file depends on sysctl registration APIs, slab allocation, network namespace state, and XFRM constants/fields from `net/xfrm.h`. Runtime behavior also depends on `init_user_ns` visibility rules and the per-net lifecycle driven by `xfrm_policy.c`.

## Integration Points

- `xfrm_policy.c` calls `xfrm_sysctl_init()` during XFRM per-net initialization and `xfrm_sysctl_fini()` during per-net exit.
- `xfrm_replay.c` and key-manager notification paths use the async event defaults indirectly through XFRM state fields and event configuration.
- `xfrm_policy.c` consults `sysctl_larval_drop` when deciding whether missing outbound states should queue/drop or return `-EREMOTE`.
- `xfrm_state.c` uses `sysctl_acq_expires` when installing temporary ACQUIRE states and arming their lifetime timer.

## Risks

- Per-net sysctl tables must be duplicated because `.data` points into each `struct net`; sharing the static table would corrupt namespace isolation.
- The table is intentionally hidden from unprivileged user namespaces. Changing `table_size` handling would expose network controls across user namespace boundaries.
- Cleanup assumes `net->xfrm.sysctl_hdr` is valid when `xfrm_sysctl_fini()` is called in `CONFIG_SYSCTL` builds.
- The `CONFIG_SYSCTL=n` branch provides init-only behavior in this file; build coverage should confirm the matching declarations and cleanup call sites compile for that configuration.

## Test/Build Signals

- Build with `CONFIG_SYSCTL=y` and `CONFIG_SYSCTL=n`.
- In the init user namespace, confirm the four sysctls appear under `net/core` and read back the documented defaults.
- In an unprivileged user namespace, confirm the sysctl table is not exported.
- Change `xfrm_larval_drop` and verify outbound missing-SA behavior changes between queued/acquire-style handling and immediate remote/drop behavior.
- Change `xfrm_acq_expires` and verify temporary ACQUIRE state timers use the configured value.
