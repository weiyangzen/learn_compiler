# Research: sources/linux/tools/perf/pmu-events/arch/x86/knightslanding/uncore-memory.json

## Purpose

This JSON file defines Intel Knights Landing uncore memory-controller events for perf. It covers MCDRAM/EDC access behavior, MCDRAM read and write queue inserts, DDR integrated memory-controller CAS counts, and memory-controller clock events.

The file contains 14 event descriptors spread across `EDC_UCLK`, `EDC_ECLK`, `iMC_DCLK`, and `iMC_UCLK` units. All descriptors are package-scoped with `PerPkg: 1`.

## Important APIs/Data Structures

The file is a JSON array of perf event descriptors. Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `Unit`, and `PerPkg`. Some clock events do not have `EventCode` or `UMask`; their event names and units are sufficient metadata for perf's uncore clock event handling.

Event families include:

- `UNC_E_EDC_ACCESS.*`: MCDRAM cache hit and miss outcomes, split by clean, dirty, and invalid states. These are valid in cache and hybrid memory modes where MCDRAM can act as cache.
- `UNC_E_RPQ_INSERTS` and `UNC_E_WPQ_INSERTS`: read and write request inserts received by the MCDRAM controller.
- `UNC_E_E_CLOCKTICKS` and `UNC_E_U_CLOCKTICKS`: EDC clock reference events for ECLK and UCLK domains.
- `UNC_M_CAS_COUNT.*`: DDR iMC CAS read, write, and aggregate counts.
- `UNC_M_D_CLOCKTICKS` and `UNC_M_U_CLOCKTICKS`: iMC DCLK and UCLK clock reference events.

## Control Flow

There is no executable control flow in the JSON. Perf consumes the descriptors as data: the build converts them into lookup tables, and runtime event selection maps each `EventName` to the proper uncore PMU unit, event code, mask, and allowed counters.

The practical measurement flow depends on the memory mode. MCDRAM cache outcome events only carry their intended meaning in cache or hybrid memory mode, while RPQ/WPQ insert events are described as valid in flat, cache, and hybrid modes.

## Dependencies

The descriptors depend on perf's pmu-events schema, Knights Landing EDC and iMC uncore PMUs, and kernel support for exposing those units. The semantics also depend on platform memory configuration: flat, cache, or hybrid MCDRAM mode changes which events are meaningful and how requests should be interpreted.

The file relies on hardware-specific units: `EDC_UCLK` for MCDRAM access classification, `EDC_ECLK` for MCDRAM controller queue and clock events, `iMC_DCLK` for CAS events and D-clock ticks, and `iMC_UCLK` for iMC U-clock ticks.

## Integration Points

This file integrates with perf's Knights Landing x86 event map and complements the CHA and M2PCIe uncore event files. Users can combine these events with cache/mesh events to relate MCDRAM hit/miss behavior, DDR CAS traffic, and fabric pressure.

The `Unit` field is the key integration point because it determines which uncore PMU owns each event. Derived metrics or manual commands may use CAS read/write counts for bandwidth-style analysis and EDC access events for MCDRAM cache effectiveness.

## Risks

Memory-mode caveats are the main measurement risk. `UNC_E_EDC_ACCESS.*` entries explicitly state that they are valid only in cache and hybrid memory mode; using them as cache hit/miss metrics in flat mode would be misleading. RPQ and WPQ insert descriptions also change meaning in cache and hybrid mode because streaming stores, writebacks, and misses are folded into the counts.

Another risk is unit confusion between `EDC_UCLK`, `EDC_ECLK`, `iMC_DCLK`, and `iMC_UCLK`. Clock events without explicit event codes need to remain associated with the correct unit, or derived ratios can use the wrong clock domain.

## Test/Build Signals

Useful signals include JSON parse success, perf pmu-events generation success, and `perf list` displaying the 14 KNL memory events under the expected uncore units. On KNL hardware, `perf stat` should accept representative EDC access, RPQ/WPQ insert, CAS count, and clock events.

Validation should also confirm that mode-sensitive descriptions remain visible in perf output so users see the cache/hybrid-mode restrictions.
