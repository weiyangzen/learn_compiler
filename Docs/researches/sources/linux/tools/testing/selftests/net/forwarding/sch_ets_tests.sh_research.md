# Research: sources/linux/tools/testing/selftests/net/forwarding/sch_ets_tests.sh

## Purpose
This file contains the reusable ETS behavioral test logic. It evaluates strict priority, DWRR, mixed scheduling, qdisc reconfiguration, and plug child qdisc behavior using callbacks supplied by an ETS core/driver.

## Important APIs/Data Structures
Key functions include `qdisc_describe`, `strict_eval`, `notraf_eval`, `__ets_dwrr_test`, `ets_qdisc_setup`, `ets_set_*`, `ets_change_quantum`, `ets_test_strict`, `ets_test_mixed`, `ets_test_dwrr`, and `ets_test_plug`. It expects external callbacks such as `ets_change_qdisc`, `ets_delete_qdisc`, `ets_start_traffic`, and `collect_stats`.

## Control Flow
Each public `ets_test_*` routine configures ETS band layout, starts traffic for selected bands, waits, gathers counters through `collect_stats`, then checks whether traffic was present, absent, or proportionally scheduled. The plug test inserts a child plug qdisc under an ETS class to verify class hierarchy behavior.

## Dependencies
It relies on shell helpers from the forwarding framework already sourced by callers, plus `tc` qdisc/filter support. It is not standalone and depends on caller-provided topology variables and callbacks.

## Integration Points
The file decouples scheduling assertions from hardware/software driver setup. It is used by `sch_ets_core.sh` and can be reused by device-specific ETS tests that implement equivalent callbacks.

## Risks
Because it evaluates ratios from observed counters, results can be noisy under insufficient offered load or inaccurate stats. Callback contracts are undocumented beyond naming and argument conventions. The plug child qdisc path depends on class IDs created by the active ETS configuration.

## Test/Build Signals
Signals are `check_err` and `log_test` calls inside the evaluation functions. It provides no standalone exit or build signal.
