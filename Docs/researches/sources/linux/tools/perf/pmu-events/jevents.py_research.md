# Research: sources/linux/tools/perf/pmu-events/jevents.py

## Purpose
`jevents.py` converts architecture PMU event and metric JSON directories into generated C source. The output embeds compact event/metric tables and lookup functions used by perf at runtime.

## Important APIs and Data Structures
Key globals track regular and sys event/metric tables, pending table entries, architecture standard events, and metric-group descriptions. `BigCString` deduplicates and suffix-folds C strings to reduce relocation and storage cost. `JsonEvent` normalizes parsed JSON records into fields matching `struct pmu_event` and `struct pmu_metric`.

## Control Flow
`main()` parses `arch`, `model`, `starting_dir`, and optional output path. It scans selected architecture directories twice: a preprocessing pass loads arch-standard events and gathers strings, then `_bcs.compute()` builds the compact string store, and a processing pass emits C arrays. It finishes by printing CPU/system mapping tables, decompression helpers, lookup iterators, and metric-group description lookup code.

## Dependencies
The script uses `argparse`, `csv`, `json`, `os`, `collections`, and `metric.py`. The generated C code depends on `pmu-events/pmu-events.h`, perf PMU utilities, CPU ID lookup, PMU wildcard matching, and string comparison helpers.

## Integration Points
This is the bridge between JSON event catalogs and perf's compiled PMU event ABI. The generated functions implement declarations from `pmu-events.h`, including event iteration, metric iteration, event lookup, metric lookup, core table lookup, system table lookup, and metric-group description lookup.

## Risks
The generator relies on global mutable state and pending table flushing, so traversal order and table-name boundaries matter. JSON schema drift can break `JsonEvent` normalization. The code emits C as formatted strings, making syntax errors possible if escaping is wrong. Broad exception wrapping improves location reporting but can obscure root causes.

## Test and Build Signals
Strong signals are successful generation for `all` and selected models, compilation of the generated C, runtime `perf list`/`perf stat -M` behavior, and unit coverage from `metric_test.py` for expression handling.
