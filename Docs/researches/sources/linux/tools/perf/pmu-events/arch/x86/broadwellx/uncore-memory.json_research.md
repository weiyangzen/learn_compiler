# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/uncore-memory.json

## Purpose

This file is the Broadwell-X perf PMU event table for integrated memory controller (`iMC`) uncore events. It exposes named perf events for DRAM CAS traffic, activates, precharges, refreshes, major controller modes, memory power states, rank and bank-level CAS counts, queue occupancy, read/write queue behavior, and related throttling or preemption signals.

The table is JSON metadata rather than executable code. It lets perf map names such as `UNC_M_CAS_COUNT.RD`, `LLC_MISSES.MEM_READ`, `UNC_M_POWER_CKE_CYCLES.RANK0`, and `UNC_M_RD_CAS_RANK4.BANKG2` to Broadwell-X iMC event encodings.

## Important APIs and Data Structures

The file is a JSON array with 326 event objects. Every object has `EventName`, `BriefDescription`, `Counter`, `PerPkg`, and `Unit`; all entries use `Unit: iMC` and `PerPkg: 1`.

Important fields are:

- `EventName`: perf-visible event name. Most events use the `UNC_M_*` memory-controller namespace, with two `LLC_MISSES.*` aliases derived from iMC CAS counts.
- `EventCode`: hardware event selector. It is present on 324 records; `UNC_M_CLOCKTICKS_P` and deprecated `UNC_M_DCLOCKTICKS` omit it.
- `UMask`: subevent selector. It is present on 295 records and omitted for events that are selected only by event code or counter identity.
- `Counter`: allowed counter set. Most events use `0,1,2,3`; `UNC_M_CLOCKTICKS` uses the dedicated `FIXED` counter.
- `ScaleUnit`: present on `LLC_MISSES.MEM_READ` and `LLC_MISSES.MEM_WRITE` as `64Bytes`, reflecting cache-line-sized memory traffic.
- `Deprecated`: present only on `UNC_M_DCLOCKTICKS`, whose description points users to `UNC_M_CLOCKTICKS_P`.
- `PublicDescription`: present on 306 records and carries key hardware semantics.

Major event families include `UNC_M_ACT_COUNT`, `UNC_M_BYP_CMDS`, `UNC_M_CAS_COUNT`, clockticks, DRAM precharge/refresh, ECC correction, `UNC_M_MAJOR_MODES`, memory power and throttling groups, preemption/precharge counts, read CAS priority, rank/bank read and write CAS tables, RPQ/WPQ queue events, and write/read major-mode transition events.

## Control Flow

There is no executable control flow inside the file. The effective flow is the perf event metadata pipeline:

1. Perf's pmu-events generator parses the Broadwell-X JSON event tables.
2. Each iMC event object is validated and emitted into generated event metadata.
3. A runtime perf command resolves a user event name to one of these descriptors.
4. Perf programs the iMC uncore PMU using `EventCode`, `UMask`, `Counter`, and package scope.
5. The hardware counter reports memory-controller activity for the selected channel/unit instance and package-level context.

The data itself expresses several measurement families. `UNC_M_CAS_COUNT.*` separates reads, writes, underfills, read-major-mode, and write-major-mode counts. Rank and bank families use regular event-code and mask patterns for per-rank/per-bank CAS monitoring. Power groups count CKE, throttle, self-refresh, power-down, and channel power states.

## Dependencies

This file depends on the Linux perf pmu-events JSON schema and Broadwell-X iMC PMON definitions. Raw values for CAS, ACT, PRE, refresh, queue, power, and rank/bank events must match the memory-controller hardware.

It depends on perf support for the `iMC` uncore unit, fixed counters, package-scoped uncore events, string-encoded numeric fields, and optional schema fields such as `ScaleUnit` and `Deprecated`. The `LLC_MISSES.MEM_READ` and `LLC_MISSES.MEM_WRITE` aliases also depend on perf treating `ScaleUnit: 64Bytes` consistently with the event's cache-line semantics.

## Integration Points

The table integrates with `tools/perf/pmu-events` as the Broadwell-X memory topic. Generated metadata from this file is used by `perf list`, `perf stat`, and other perf commands that accept named events.

The `Unit` field connects each event to the iMC PMU. `Counter` protects fixed-counter and programmable-counter scheduling constraints. `ScaleUnit` supports user-facing scaling for memory-read and memory-write LLC-miss aliases. `Deprecated` allows tooling and documentation to retain a legacy event name while steering users toward `UNC_M_CLOCKTICKS_P`.

The file also acts as hardware documentation for memory-controller analysis. The long descriptions explain how CAS commands map to reads, writes, underfills, major modes, and page activity, which is needed to interpret bandwidth and page-miss metrics correctly.

## Risks

The biggest risk is producing plausible but incorrect memory statistics. Many rank and bank events differ by small event-code or mask changes; a typo can silently redirect counts to the wrong rank, bank, bank group, or access type.

Derived and alias events need special care. `LLC_MISSES.MEM_READ` and `LLC_MISSES.MEM_WRITE` use the same encodings as read/write CAS counts and add `ScaleUnit: 64Bytes`; changing one side without the other can make bandwidth-style reporting inconsistent.

Optional fields are intentional. `UNC_M_CLOCKTICKS` uses `Counter: FIXED`; `UNC_M_CLOCKTICKS_P` and deprecated `UNC_M_DCLOCKTICKS` omit `EventCode`; many event-code-only records omit `UMask`. Overzealous schema normalization could turn valid hardware descriptors into invalid or misleading ones.

The rank/bank table is large and repetitive, so mechanical edits can drop one rank, duplicate a bank mask, or create naming inconsistencies. `UNC_M_DCLOCKTICKS` is explicitly deprecated and should not be revived as the preferred event.

## Test and Build Signals

`jq empty sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/uncore-memory.json` succeeds, confirming JSON syntax.

Structural signals from the current file:

- 326 event objects.
- 326 `iMC` unit entries.
- 326 records with `EventName`, `BriefDescription`, `Counter`, `PerPkg`, and `Unit`.
- 324 records with `EventCode`.
- 295 records with `UMask`.
- 306 records with `PublicDescription`.
- 2 records with `ScaleUnit: 64Bytes`.
- 1 deprecated record: `UNC_M_DCLOCKTICKS`.
- All records have `PerPkg` set to `1`.

Future validation should confirm JSON parsing, successful perf pmu-events generation, unique event names, preserved fixed-counter and deprecated-event exceptions, and unchanged rank/bank family patterns unless backed by Broadwell-X hardware documentation.
