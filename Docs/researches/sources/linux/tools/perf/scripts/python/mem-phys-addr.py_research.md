# Research: sources/linux/tools/perf/scripts/python/mem-phys-addr.py

## Purpose
This perf script resolves sampled physical addresses to `/proc/iomem` ranges and prints counts by memory type or device region.

## Important APIs and Data Structures
`IomemEntry` is an immutable dataclass containing range bounds, indentation depth, and label. Global `iomem` maps indent levels to ordered entries, `children` tracks parent-child iomem hierarchy, and `load_mem_type_cnt` counts matched samples. Main functions are `parse_iomem`, `find_memory_type`, `print_memory_type`, and `process_event`.

## Control Flow
`trace_begin` parses `/proc/iomem`. Each `process_event` checks for a `sample.phys_addr`, finds the deepest matching iomem entry, increments its count, and records the first event name. `trace_end` rolls child counts into parents and prints a sorted hierarchical table with percentages.

## Dependencies
It depends on `PERF_EXEC_PATH` for perf Python path setup, `/proc/iomem` readability, Python dataclasses, `bisect`, `collections`, and perf samples that include `phys_addr`.

## Integration Points
The integration is perf's `process_event(param_dict)` callback. It is useful with perf events configured to include physical addresses in samples.

## Risks
`find_memory_type` assumes entries within each indent level are sorted by begin address as `/proc/iomem` is parsed. Restricted `/proc/iomem` contents can collapse useful labels or addresses. If no sample has `phys_addr`, output totals may be zero and percentages are not meaningful.

## Test and Build Signals
No local test exists. Runtime validation is a perf script run with physical-address sampling and a final table containing expected `/proc/iomem` ranges.
