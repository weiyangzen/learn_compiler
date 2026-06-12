# Research: sources/linux/arch/powerpc/perf/hv-gpci-requests.h

## Purpose
Defines the catalog of hypervisor GPCI request layouts and perf-exposable counters through a macro-driven DSL. It is effectively a schema file used to generate request-specific structures, metadata, and event descriptions for hypervisor performance counter interfaces.

## Important APIs/data structures
- Request-definition pattern using `REQUEST_NAME`, `REQUEST_NUM`, `REQUEST_IDX_KIND`, `REQUEST(...)`, and field macros like `__count`, `__field`, and `__array`.
- Concrete request entries include:
  `dispatch_timebase_by_processor`,
  `entitled_capped_uncapped_donated_idle_timebase_by_partition`,
  `system_performance_capabilities`,
  `partition_hypervisor_queuing_times`,
  `system_hypervisor_times`,
  `system_tlbie_count_and_time`,
  `partition_instruction_count_and_time`,
  plus several conditionally compiled counter-info-v6 requests.
- Included helper files `req-gen/_begin.h` and `req-gen/_end.h` bracket code generation.

## Control flow
- This header is not compiled directly; it is included under different macro definitions to generate request-specific code/data elsewhere.
- Each `REQUEST(...)` block describes byte offsets and field sizes within a hypervisor response record, distinguishing actual counters (`__count`) from metadata (`__field`) and uninterpreted payload (`__array`).
- Conditional `ENABLE_EVENTS_COUNTERINFO_V6` sections add or remove request families based on supported hypervisor counter-info versions.

## Dependencies
- Depends on the request-generation framework under `req-gen/`.
- Tied to the external “getPerfCountInfo” document and matching hypervisor wire formats.
- Related to `hv-common.c` capability querying and broader hypervisor perf support, though this file itself is schema-only.

## Integration points
- Provides source material for generated hypervisor PMU request definitions and perf event exposure.
- Encodes user-visible request index kinds such as `"phys_processor_idx=?"`, `"sibling_part_id=?"`, and `"starting_index=0xffffffff"`.

## Risks
- Offset/size declarations are hand-maintained against an external specification; any mismatch corrupts generated parsers or perf counter exposure.
- The macro DSL is compact but non-obvious, so edits require care to preserve generator expectations.
- Conditional versioning means older/newer hypervisor interfaces can expose materially different request sets.

## Test/build signals
- The header’s structure and comments make clear it is generator input rather than ordinary C logic.
- Because it encodes on-wire schema, correctness is primarily validated by generated-code compilation and live hypervisor interoperability.
