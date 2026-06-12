# Research: sources/linux/drivers/soc/qcom/rpmh-rsc.c

## Purpose
`rpmh-rsc.c` drives Qualcomm RPMh Resource State Coordinator hardware. It programs Trigger Command Sets for active, sleep, wake, and control states; handles active-transfer completion interrupts; flushes cached sleep/wake votes during low-power entry; and probes the RSC/TCS layout from hardware and device tree.

## Important APIs/Data Structures
The file uses `struct rsc_drv` and `struct tcs_group` from `rpmh-internal.h`. Version-specific register offset tables support RSC hardware major versions before and after 3.0. Important helpers include `tcs_reg_addr()`, `tcs_cmd_addr()`, `write_tcs_reg_sync()`, `get_tcs_for_msg()`, `claim_tcs_for_req()`, `__tcs_buffer_write()`, `rpmh_rsc_send_data()`, `rpmh_rsc_write_ctrl_data()`, `rpmh_rsc_invalidate()`, and `rpmh_rsc_write_next_wakeup()`.

## Control Flow
Probe first requires command DB readiness because RPMh children depend on it. It reads `qcom,drv-id`, maps the named `drv-N` resource, determines RSC version, selects register offsets, parses `qcom,tcs-offset` and `qcom,tcs-config`, initializes locks/wait queues, requests the DRV IRQ, registers CPU PM or genpd notifiers when hardware solver mode is absent, enables active TCS interrupts, initializes the embedded RPMh cache, stores driver data, and populates children.

Active requests enter through `rpmh_rsc_send_data()`: it selects an active TCS or borrowed wake TCS, waits for a free non-conflicting TCS under `drv->lock`, stashes the request, marks the TCS in use, writes command registers, and triggers AMC mode. `tcs_tx_done()` handles completion IRQs, clears trigger/enable state, clears the in-use bit, wakes waiters, and calls `rpmh_tx_done()`.

Sleep/wake requests use `rpmh_rsc_write_ctrl_data()` to place commands in free TCS slots without triggering. Low-power notifiers call `rpmh_flush()` through `rpmh.c`, and this file writes next-wakeup control data when supported.

## Dependencies
The driver depends on platform devices, OF parsing, IRQs, MMIO, CPU PM, generic PM domains, runtime PM, arch timer, command DB, TCS public definitions, and `rpmh-internal.h`. It creates tracepoints through `trace-rpmh.h`.

## Integration Points
`rpmh.c` calls the exported-internal RSC functions for active sends, sleep/wake programming, invalidation, and next wakeup. Child devices are populated beneath the RSC node after the controller is ready. PM integration occurs either through CPU PM notifiers or genpd notifiers, depending on platform topology and solver support.

## Risks
Concurrency and ordering dominate the risk. Active transfers must avoid sending conflicting resource addresses while another TCS is in flight. Borrowing wake TCSes for active transfers requires disabling stale wake commands and interrupts at the right time. Low-power flushing requires IRQs disabled and careful lock ordering so no active transfer races with sleep/wake programming. Register offset selection must match hardware version. Device-tree TCS configuration is heavily validated but remains critical.

## Test/Build Signals
The driver registers at `core_initcall(rpmh_driver_init)` for `"qcom,rpmh-rsc"`. Runtime signals include successful child population, active RPMh requests completing through IRQs, no `NOTIFY_BAD` low-power failures, and tracepoints for send/done events. Build coverage needs command DB, TCS definitions, PM domain, CPU PM, and arch timer support. No in-file self-test exists.
