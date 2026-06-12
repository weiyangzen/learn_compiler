# Research: sources/linux/tools/perf/pmu-events/arch/x86/tigerlake/uncore-memory.json

## Purpose

`uncore-memory.json` defines Tiger Lake memory-controller free-running uncore events. The file exposes read CAS, write CAS, and total request counters for two integrated memory-controller free-running PMU units.

## Important APIs/Data Structures

The file contains 6 event descriptors:

- `UNC_MC0_RDCAS_COUNT_FREERUN`, `UNC_MC0_TOTAL_REQCOUNT_FREERUN`, and `UNC_MC0_WRCAS_COUNT_FREERUN` for `imc_free_running_0`.
- `UNC_MC1_RDCAS_COUNT_FREERUN`, `UNC_MC1_TOTAL_REQCOUNT_FREERUN`, and `UNC_MC1_WRCAS_COUNT_FREERUN` for `imc_free_running_1`.

Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, and `BriefDescription`. All entries use `EventCode` `0xff` and `PerPkg` `1`. Umasks distinguish total request count (`0x10`), read CAS count (`0x20`), and write CAS count (`0x30`). Counter slots are fixed across the two free-running units: counters `0` through `2` for MC0 and `3` through `5` for MC1.

## Control Flow

Perf maps each event name to the corresponding `imc_free_running_*` PMU unit and fixed free-running counter. Users collect these counters to derive DRAM read/write traffic and aggregate request rates. Because the descriptions define requests as 64-byte transfers, higher-level metrics can convert counts to bandwidth by multiplying by cache-line size and dividing by elapsed time.

## Dependencies

These descriptors depend on Tiger Lake exposing two memory-controller free-running PMU units with the named unit strings. The interpretation depends on the hardware convention that read and write CAS requests represent 64-byte transfers, while total request counts include combined read and write requests entering the controller.

## Integration Points

The file integrates with Tiger Lake uncore event discovery and with memory-bandwidth metrics in `tgl-metrics.json`, especially system and memory bandwidth formulas that need package-level DRAM read/write counts. It also complements raw core memory events by providing package-scoped memory-controller traffic rather than per-core cache behavior.

## Risks

The main semantic risk is assuming that every counted request maps one-to-one to external memory bandwidth. The descriptions note that writes to the same cache line may be combined, so total request count and CAS transfer count answer different questions. Free-running counter slots are fixed, so incorrect `Counter` values would silently bind the wrong hardware source. Multi-controller aggregation must avoid mixing MC0 and MC1 units inconsistently.

## Test/Build Signals

Expected signals are successful JSON parsing, generated event tables with the six `UNC_MC*` free-running names, and `perf list` showing `imc_free_running_0` and `imc_free_running_1` events. On matching hardware, `perf stat` should open all six events and report monotonically increasing package-level counts under memory traffic.
