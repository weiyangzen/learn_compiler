# Research: sources/linux/tools/perf/tests/shell/lib/coresight.sh

## Purpose
Shared helper for CoreSight shell tests, handling prerequisite checks and AUX trace validation.

## Important APIs/Data Structures
Defines `PERFRECMEM`, `PERFRECOPT`, `TOOLS`, `DIR`, `BIN`, `DATD`, `STATD`, `err`, `check_val_min`, `perf_dump_aux_verify`, and `perf_dump_aux_tid_verify`.

## Control Flow
On source, it skips if the test binary is not executable or `cs_etm` is absent. Packet verification dumps perf report AUX text, counts `I_ATOM_F`, `I_ASYNC`, and `I_TRACE_INFO`, writes CSV stats, and enforces minimums. TID verification compares workload TIDs against `CID`/`VMID` values in AUX dump output.

## Dependencies
Requires perf report dump support, CoreSight ETM, grep/sed/sort, and optional env overrides for data/stat dirs.

## Integration Points
Sourced by all CoreSight driver scripts.

## Risks
Helper exits during source on missing prerequisites. Packet-name assumptions are ETMv4/ETF-specific.

## Test/Build Signals
Exits 2 for missing binary/PMU, 1 for validation failure, 0 when called checks pass.
