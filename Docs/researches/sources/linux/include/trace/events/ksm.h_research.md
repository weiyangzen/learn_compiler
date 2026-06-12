# Research: sources/linux/include/trace/events/ksm.h

## Purpose
`ksm.h` defines Kernel Samepage Merging tracepoints for scan cycles, page merge/remove operations, advisor decisions, and KSM enter/exit.

## Important APIs/data structures
- `TRACE_SYSTEM` is `ksm`.
- Trace events: `ksm_merge_one_page`, `ksm_merge_with_ksm_page`, `ksm_remove_ksm_page`, `ksm_remove_rmap_item`, `ksm_advisor`, `ksm_start_scan`, `ksm_stop_scan`, `ksm_enter`, `ksm_exit`
- Event classes/templates: `ksm_scan_template`, `ksm_enter_exit_template`
- Event classes record scan sequence, rmap entry counts, mm pointers, PFNs, rmap items, KSM page pointers, errors, advisor pages-to-scan, and enter/exit status.

## Control flow
KSM emits start/stop scan events, per-page merge/remove traces as rmap items are processed, advisor updates when scan sizing changes, and enter/exit events for mm participation.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; payloads come from KSM scanner and rmap structures.

## Integration points
Helps diagnose memory deduplication effectiveness, scan cost, and why pages or mms enter/leave KSM.

## Risks
Pointer-heavy payloads require correlation and may be obscured by pointer restrictions; scan traces can be noisy on large systems.

## Test/build signals
Build signal is KSM tracepoint prototype matching; runtime signal is `events/ksm/*` with KSM enabled and mergeable VMAs.
