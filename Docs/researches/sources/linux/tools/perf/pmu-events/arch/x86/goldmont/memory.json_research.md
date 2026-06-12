# Research: sources/linux/tools/perf/pmu-events/arch/x86/goldmont/memory.json

## Purpose

`memory.json` defines three Goldmont core PMU aliases for memory-ordering machine clears and page-split misaligned memory references. It is a focused event table for diagnosing expensive memory behavior that is not simply a cache miss.

## Important APIs/data structures

The top-level JSON value is an array of three event objects. Observed fields are `BriefDescription`, `PublicDescription`, `EventName`, `EventCode`, `UMask`, `Counter`, `PEBS`, and `SampleAfterValue`.

The aliases are:

- `MACHINE_CLEARS.MEMORY_ORDERING` for machine clears caused by memory ordering issues.
- `MISALIGN_MEM_REF.LOAD_PAGE_SPLIT` for misaligned load references that split across pages.
- `MISALIGN_MEM_REF.STORE_PAGE_SPLIT` for misaligned store references that split across pages.

`PEBS` appears on selected entries, indicating precise-event support where available. `SampleAfterValue` provides default sample periods for sampling workflows.

## Control flow

There is no executable control flow. Perf consumes the table as raw event metadata, generates aliases, and programs core counters with the listed event code and mask values when users select these names.

## Dependencies

The file depends on perf's JSON event schema, Goldmont core PMU model matching, and hardware definitions for memory-ordering machine clears and page-split misaligned load/store references.

## Integration points

These aliases integrate with Goldmont cache, virtual-memory, and pipeline analysis by identifying memory hazards that cache-hit/miss counts alone do not explain. Page-split events are useful when paired with data layout investigations, while memory-ordering clears can be paired with machine-clear and pipeline recovery counters.

## Risks

The page-split events only capture a specific misalignment pattern: references split across pages. They are not a complete count of all unaligned accesses. `MACHINE_CLEARS.MEMORY_ORDERING` counts recovery events, not the underlying source instruction or synchronization pattern. PEBS support should be verified before relying on precise attribution.

## Test/build signals

Structural validation should parse the JSON and confirm three event objects. Build validation is successful perf event-table generation. Runtime validation should check `perf list` for `MACHINE_CLEARS.MEMORY_ORDERING` and `MISALIGN_MEM_REF.*`, then use targeted workloads with page-split loads/stores or memory-ordering hazards on Goldmont hardware.
