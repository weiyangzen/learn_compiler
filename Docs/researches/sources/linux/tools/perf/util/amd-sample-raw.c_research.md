# Research: sources/linux/tools/perf/util/amd-sample-raw.c

## Purpose

Decodes AMD IBS raw sample MSR payloads into textual diagnostics for `perf report/script -D` style dumps.

## Important APIs/Data Structures

Public APIs are `evlist__amd_sample_raw` and `evlist__has_amd_ibs`. Static state tracks CPU family/model, IBS fetch/op PMU type IDs, and capability flags for Zen4 extensions, load latency, and DTLB page size. It decodes `union ibs_fetch_ctl`, `ic_ibs_extd_ctl`, `ibs_op_ctl`, `ibs_op_data`, `ibs_op_data2`, and `ibs_op_data3`.

## Control Flow

`evlist__has_amd_ibs` scans PMU mappings from the perf environment to find IBS event types, reads AMD capabilities, and parses CPUID. During raw sample dumping, `evlist__amd_sample_raw` filters for sample records with raw data, maps the event to its evsel, validates enable/valid bits, and dispatches to fetch or op dump functions. Dump helpers print decoded fields with erratum-specific handling for Zen family/model cases.

## Dependencies

Depends on AMD IBS register definitions, perf session/env/evlist/sample-raw/sample structures, debug logging, and standard printing. It relies on PMU mapping/capability strings in the perf data environment.

## Integration Points

Invoked by raw sample dump code when AMD IBS is present. The decoded output augments generic raw sample data with architecture-specific meanings.

## Risks

Static global PMU type/capability state assumes one active environment at a time. Raw payload layout is cast directly to IBS register unions and must match kernel sample format. CPU erratum handling is model-specific and can become stale as new AMD CPUs appear.

## Test/Build Signals

Validate with perf.data from IBS fetch and IBS op events across Zen generations, invalid enable/valid bits, missing PMU mappings, Zen4 capabilities, and raw dumps containing branch/linear/physical addresses.
