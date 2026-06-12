# Research: sources/linux/tools/perf/pmu-events/arch/x86/grandridge/uncore-power.json

## Purpose

This JSON file defines the Grand Ridge uncore power-control PMU clocktick alias for perf. It contains one package-scoped event, `UNC_P_CLOCKTICKS`, for the `PCU` unit. The alias provides a baseline cycle count for the power control unit.

## Important APIs/Data Structures

The file is a top-level JSON array with a single event object. The object uses `EventName: "UNC_P_CLOCKTICKS"`, `EventCode: "0x01"`, `Unit: "PCU"`, `Counter: "0,1,2,3"`, and `PerPkg: "1"`. It has both `BriefDescription` and `PublicDescription`, but no `UMask` because the base event code is sufficient for this alias.

## Control Flow

There is no executable control flow. Perf event tooling reads the one JSON object and exposes it as a PCU PMU alias. At runtime, selecting the alias programs event code `0x01` on a compatible PCU uncore counter.

## Dependencies

The file depends on Grand Ridge exposing a `PCU` uncore PMU with four programmable counters and package-level event routing. It also depends on perf's PMU event parser accepting minimal event objects that omit `UMask` when not needed.

## Integration Points

The alias integrates with the Grand Ridge PMU event catalog as the power-control-unit timing signal. It can be used as a denominator or sanity signal alongside memory powerdown, memory throttle, and other uncore activity events from the Grand Ridge directory. Because it is a clocktick event, it is useful for normalizing PCU residency or activity measurements when additional PCU aliases are present elsewhere or added later.

## Risks

The small file size means schema mistakes are easy to miss unless minimal-object coverage is tested. Since the event is package-scoped, interpreting it as a core cycle count would be incorrect. The absence of a `UMask` is intentional for the clocktick event; tooling that incorrectly requires masks for all events would reject this valid entry.

## Test/Build Signals

The file parses as valid JSON and contains one event object. Build validation should accept the missing `UMask` field. Runtime smoke testing should show `UNC_P_CLOCKTICKS` under Grand Ridge perf events on supported systems and allow the alias to be programmed on counters `0,1,2,3`.
