# Research: sources/linux/include/trace/events/huge_memory.h

## Purpose
`huge_memory.h` defines transparent huge page and khugepaged tracepoints for PMD scans, collapse attempts, isolate/swapin phases, file scans, and scan summaries.

## Important APIs/data structures
- `TRACE_SYSTEM` is `huge_memory`.
- Trace events: `mm_khugepaged_scan_pmd`, `mm_collapse_huge_page`, `mm_collapse_huge_page_isolate`, `mm_collapse_huge_page_swapin`, `mm_khugepaged_scan_file`, `mm_khugepaged_collapse_file`, `mm_khugepaged_scan`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Events use collapse/result enums, mm pointers, PFNs, scan counters, hpage flags, file name/index fields, and status values.

## Control flow
khugepaged and THP code emit scan events before/after checking address ranges, collapse events when attempting hugepage creation, and status events for isolate, swapin, and file collapse outcomes.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; relies on THP/khugepaged status enums and memory-management structures from call sites.

## Integration points
Consumed by memory-management diagnostics to explain why THP collapse succeeds or fails for anonymous and file-backed memory.

## Risks
Status enums must stay synchronized with THP result definitions; traces include mm pointers and may be high-volume on active workloads.

## Test/build signals
Compile coverage from MM tracepoint call sites; runtime signal is `events/huge_memory/*` when THP and khugepaged are enabled.
