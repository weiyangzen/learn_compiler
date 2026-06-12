# Research: sources/linux/net/mac80211/rate.h

## Purpose

`rate.h` declares the internal mac80211 rate-control interface shared by the generic rate layer, station management, drivers, debugfs, and rate-control algorithms. It defines the selected-controller reference object and inline helpers for per-station allocation, freeing, and debugfs registration.

## Important APIs/Data Structures

- `struct rate_control_ref` stores selected `rate_control_ops` and controller-private global state.
- `rate_control_get_rate()`, `rate_control_tx_status()`, `rate_control_rate_init()`, and `rate_control_rate_update()` are the main runtime hooks.
- `rate_control_alloc_sta()` initializes `sta->rate_ctrl_lock` and calls algorithm `alloc_sta()`.
- `rate_control_free_sta()` calls algorithm `free_sta()`.
- `rate_control_add_sta_debugfs()` and `rate_control_add_debugfs()` conditionally install debugfs files when `CONFIG_MAC80211_DEBUGFS` is enabled.
- `ieee80211_check_rate_mask()`, `ieee80211_init_rate_ctrl_alg()`, and `rate_control_deinitialize()` manage configuration/lifecycle.
- `rc80211_minstrel_init()` and `rc80211_minstrel_exit()` are declared or stubbed depending on `CONFIG_MAC80211_RC_MINSTREL`.

## Control Flow

The header is mostly declarations, but its inline helpers are part of station lifecycle. When a station receives rate-control state, the spinlock is initialized before delegating to the algorithm. When a station is removed, the algorithm private station state is freed through the stored controller reference. Debugfs helpers check for configured controller, debugfs directories, and optional algorithm callbacks before creating files.

## Dependencies

This header depends on mac80211 public definitions, SKB/netdevice types, `ieee80211_i.h`, `sta_info.h`, and driver ops. Debugfs helper declarations depend on `struct debugfs_short_fops` and debugfs functions when the debugfs config is enabled.

## Integration Points

The header is the contract between `rate.c`, minstrel, station setup/teardown, and mac80211 debugfs setup. It also gates minstrel registration so builds without minstrel still compile with no-op init/exit helpers.

## Risks

The inline helpers assume `sta->rate_ctrl` and corresponding algorithm callbacks are valid on free paths. Missing debugfs guards could expose null callbacks, but the helpers check optional hooks. Because lock initialization is tied to allocation, callers must not bypass `rate_control_alloc_sta()` when using software rate control.

## Test/Build Signals

Build signals include missing declarations when rate-control ops change, debugfs config coverage, and minstrel config coverage. Runtime signals are mostly inherited from `rate.c` and algorithms. Useful validation includes building with and without `CONFIG_MAC80211_DEBUGFS` and `CONFIG_MAC80211_RC_MINSTREL`, plus station allocation/free paths under software RC.
