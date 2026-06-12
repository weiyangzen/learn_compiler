# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellde/uncore-memory.json

## Purpose

`uncore-memory.json` defines 322 Broadwell-DE integrated memory controller (`iMC`) uncore PMU events for perf. The table covers DRAM command counts, memory-controller clock ticks, refresh/precharge/activate behavior, ECC correction events, major-mode residency, power/throttling states, read/write queue behavior, rank-specific CAS activity, and VMSE/write-push occupancy. It is a declarative hardware event table, not executable code.

## Important APIs/Data Structures

The top-level JSON value is an array of event objects following perf's PMU event schema. Key fields are:

- `EventName`: perf alias, typically starting with `UNC_M_`, such as `UNC_M_CAS_COUNT.RD`, `UNC_M_MAJOR_MODES.READ`, or rank-specific `UNC_M_RD_CAS_RANK0.*` and `UNC_M_WR_CAS_RANK7.*`.
- `EventCode`: hardware event selector for the iMC PMU event.
- `UMask`: subevent mask identifying operation type, rank/channel condition, mode, or filter variant.
- `Counter`: supported iMC counters, consistently `0,1,2,3` in the inspected entries.
- `Unit`: always `iMC`, binding the aliases to the integrated memory controller uncore PMU.
- `PerPkg`: always `1`, indicating package-level uncore accounting.
- `BriefDescription` and optional `PublicDescription`: human-readable descriptions for perf documentation and event discovery.

Important event families include `UNC_M_ACT_COUNT`, `UNC_M_CAS_COUNT`, `UNC_M_DRAM_REFRESH`, `UNC_M_MAJOR_MODES`, `UNC_M_POWER_*`, `UNC_M_PRE_COUNT`, rank-specific read/write CAS groups, `UNC_M_RPQ_*`, `UNC_M_WPQ_*`, `UNC_M_WMM_TO_RMM`, and `UNC_M_WRONG_MM`.

## Control Flow

This file contains no functions or branches. Its control flow is external and table-driven:

1. Perf's event generation tooling reads the JSON objects for the Broadwell-DE model.
2. Event aliases are emitted into generated PMU event tables.
3. When a user requests an alias, perf maps the alias to an iMC PMU programming tuple composed of event code, umask, counter constraints, and package scope.
4. Related metric derivations are left to users or higher-level tooling; for example descriptions mention deriving page misses from activate and precharge counts, but no formula is implemented here.

The data expresses variants by sharing an `EventCode` across entries and changing `UMask` and `EventName` suffixes. This pattern is especially visible in CAS count, major-mode, power CKE/throttle cycles, and rank-specific CAS groups.

## Dependencies

The file depends on perf's JSON event schema, the Broadwell-DE model mapping, and Linux perf support for the `iMC` uncore PMU. It also depends on the hardware-defined meaning of event codes and masks. No other project source file is referenced directly from this JSON, but downstream tooling expects stable field names and valid JSON syntax.

## Integration Points

Integration is through `tools/perf/pmu-events` table generation and the perf event alias mechanism. `Unit: iMC` connects these aliases to memory-controller PMU devices, while `PerPkg: 1` informs package-level interpretation and aggregation. The descriptions are also surfaced through perf's event discovery output, so text quality affects user understanding as well as generated documentation.

## Risks

The large number of related entries creates a maintenance risk for copy/paste mistakes in `EventName`, `EventCode`, `UMask`, or rank suffixes. Rank-specific groups are particularly sensitive because many entries differ only by rank number and mask. Some descriptions appear to contain typos or broad wording, so generated user-facing help may be imprecise even when event programming data is correct. Missing or incorrect `Unit`/`PerPkg` values would misplace aliases or confuse package-level accounting. Since memory-controller behavior depends on DIMM topology, ranks, ECC mode, and hardware policy, users can misinterpret valid counts if they treat every event as universally meaningful.

## Test/Build Signals

Structural validation should parse the file as JSON and confirm it contains the expected array of 322 objects. In the inspected source, every event reports `Unit: iMC`, and observed fields are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`. Build-level validation comes from perf PMU event table generation. Runtime validation is best done with `perf list`/event selection on Broadwell-DE hardware or a model-aware perf test harness, with extra attention to representative families such as CAS counts, major modes, power events, and rank-specific aliases.
