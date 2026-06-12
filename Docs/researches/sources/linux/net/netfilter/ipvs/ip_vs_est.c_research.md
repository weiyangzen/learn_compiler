# Research: sources/linux/net/netfilter/ipvs/ip_vs_est.c

## Purpose
`ip_vs_est.c` implements IPVS rate estimation for total, service, and destination statistics. It periodically reads per-cpu counters, computes smoothed connection, packet, and byte rates, and spreads estimator work across one or more namespace-local kthreads.

## Important APIs and Data Structures
- `ip_vs_chain_estimation()` reads per-cpu counters for each `struct ip_vs_stats` in a chain, writes aggregate `kstats`, and updates exponentially smoothed rates in `struct ip_vs_estimator`.
- `struct ip_vs_est_kt_data` represents an estimator kthread slot with tick rows, chain limits, counters, timer position, and task pointer.
- `struct ip_vs_est_tick_data` groups estimator chains for one tick row and tracks present/full chains.
- `ip_vs_start_estimator()` places a stats object on the temporary list and ensures kthread slot 0 exists.
- `ip_vs_stop_estimator()` removes a stats object from a temp list or kthread chain, frees empty tick data, and stops or destroys unused kthread contexts.
- `ip_vs_est_reload_start()`, `ip_vs_est_kthread_start()`, `ip_vs_est_kthread_stop()`, and `ip_vs_estimation_kthread()` manage estimator task lifecycle.
- `ip_vs_est_calc_phase()` and `ip_vs_est_calc_limits()` benchmark and establish chain sizing before distributing estimators.
- `ip_vs_zero_estimator()` and `ip_vs_read_estimator()` reset and decode scaled rates.
- `ip_vs_estimator_net_init()` and `ip_vs_estimator_net_cleanup()` initialize and free namespace-local estimator state.

## Control Flow
Stats objects initially enter `ipvs->est_temp_list` through `ip_vs_start_estimator()`. Kthread 0 is created first and, when services are enabled, enters a calculation phase if no chain limit exists. The calculation phase measures how many estimators can be processed within the target per-chain time, stops other estimator threads, moves existing estimators back to the temporary list, sets `est_chain_max`, and allows normal distribution to resume.

During steady state, kthreads wake every `IPVS_EST_TICK`, process one tick row, and run `ip_vs_chain_estimation()` for every present chain in that row. Kthread 0 also drains a bounded number of temporary estimators at a time and enqueues them into available rows/chains, creating new kthread data when current slots are full and allowed by the configured CPU/thread limits.

Reload work restarts tasks when sysctl configuration changes, when estimation is paused or resumed, or when kthread creation failed and needs retry. Stopping an estimator removes it under service-side synchronization, updates row and chain occupancy bitmaps, frees empty tick data with RCU, destroys empty nonzero kthread contexts, and requests kthread 0 shutdown when no estimator work remains.

## Dependencies
This file depends on IPVS stats structures in `<net/ip_vs.h>`, per-cpu `u64_stats` synchronization, RCU hlist traversal, kthreads, delayed work issued by `ip_vs_ctl.c`, jiffies and scheduler timeouts, mutexes in `struct netns_ipvs`, cpulist/nice sysctl accessors, `kthread_should_stop()`, and service mutex ordering documented in the file header.

## Integration Points
`ip_vs_ctl.c` allocates stats for total, services, and destinations, calls `ip_vs_start_estimator()` and `ip_vs_stop_estimator()`, exposes estimator sysctls, and schedules reload work. `ip_vs_core.c` updates per-cpu packet and byte counters that estimators later aggregate. Procfs and netlink output read decoded rates through `ip_vs_read_estimator()` and reset rates through `ip_vs_zero_estimator()`.

## Risks
Estimator management has several lock domains: `service_mutex` protects list movement and kthread array changes in some paths, while `est_mutex` protects configuration and task lifecycle. Incorrect ordering can deadlock with reload work or service deletion. Kthreads walk RCU chains while estimators can be removed and stats freed after synchronization, so hlist deletion and RCU freeing must remain paired. The calculation phase deliberately stops other tasks and moves estimators without waiting for an RCU grace period, which depends on those tasks being stopped. Configuration changes to CPU lists, nice values, and run-estimation state can race with namespace cleanup unless `ipvs->enable` and generation IDs are honored.

## Test and Build Signals
Build coverage should include `CONFIG_SYSCTL`, RCU preemption variants that affect `IPVS_EST_TICK_CHAINS`, and many-CPU configurations. Runtime signals include starting the first service, adding many services/destinations in bursts, deleting estimators while kthreads run, changing `run_estimation`, `est_cpulist`, and `est_nice`, forcing kthread restart failures/retries where possible, zeroing stats, reading procfs/netlink rates, and cleaning up a namespace with active estimator threads.
