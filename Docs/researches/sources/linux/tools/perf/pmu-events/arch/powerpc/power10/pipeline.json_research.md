# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power10/pipeline.json

## Purpose

This file defines 101 Power10 raw events related to pipeline behavior. It is the main source for dispatch stalls, issue stalls, execution stalls, completion stalls, flushes, branch finish, LSU/VSU/MMA activity, superslice dispatch width, NTC behavior, and selected L2 translation invalidation delay events.

## Important APIs/Data Structures

The top-level data structure is a JSON array of raw event records, each with `EventCode`, `EventName`, and `BriefDescription`. The dominant name families are `PM_DISP_*`, `PM_EXEC_STALL_*`, `PM_CMPL_STALL*`, `PM_LSU_*`, `PM_VSU*`, `PM_NTC*`, and `PM_FLUSH*`.

Important event families include:

- Dispatch stall counters such as `PM_DISP_STALL_CYC`, `PM_DISP_STALL_FETCH`, `PM_DISP_STALL_TRANSLATION`, and branch-mispredict instruction-cache source stalls.
- Held-dispatch counters such as `PM_DISP_STALL_HELD_CYC`, `PM_DISP_STALL_HELD_SCOREBOARD_CYC`, `PM_DISP_STALL_HELD_RENAME_CYC`, and mapper-related events.
- Execution stall counters such as `PM_EXEC_STALL`, `PM_EXEC_STALL_TRANSLATION`, `PM_EXEC_STALL_LOAD`, `PM_EXEC_STALL_DMISS_L3MISS`, `PM_EXEC_STALL_STORE`, and synchronization-related stalls.
- Completion stall counters such as `PM_CMPL_STALL`, `PM_CMPL_STALL_EXCEPTION`, `PM_CMPL_STALL_MEM_ECC`, `PM_CMPL_STALL_STCX`, `PM_CMPL_STALL_LWSYNC`, and `PM_CMPL_STALL_HWSYNC`.
- Unit activity counters for LSU, VSU, fixed-point, branch, TLBIE, and MMA instructions.

## Control Flow

There is no executable control flow. The file declares event aliases that perf maps from `EventName` to `EventCode`. Higher-level Power10 metrics consume many of these aliases to compute CPI components and stall ratios. For example, `PM_DISP_STALL_CYC` feeds dispatch-stall CPI, `PM_EXEC_STALL_DMISS_L3MISS` feeds data-cache miss CPI, and `PM_CMPL_STALL` feeds completion-stall CPI.

The effective data flow is event-code registration first, then metric expression resolution by files that reference these event names.

## Dependencies

The file depends on Power10 PMU encoding support for all listed event codes. It is also a major dependency of `metrics.json`, which references many pipeline events by name. Events with L2-style long encodings, such as `PM_L2_TLBIE_SLBIE_START`, `PM_L2_TLBIE_SLBIE_DELAY`, and `PM_L2_SNP_TLBIE_SLBIE_DELAY`, require the same string-preservation discipline as core event codes.

## Integration Points

This file is the integration layer between Power10 microarchitectural pipeline counters and perf's named event system. It supports both direct event collection and derived performance views, especially CPI decomposition. It connects front-end fetch and branch effects, dispatch resource pressure, execution-unit waits, memory-miss stalls, synchronization stalls, and completion blocking into one catalog.

## Risks

The event set is broad and formula-heavy downstream, so a typo in a single `EventName` can break derived metrics silently if not validated. Similar names such as `PM_DISP_HELD_*`, `PM_DISP_STALL_HELD_*`, and `PM_DISP_STALL_*` are easy to confuse. Some descriptions distinguish NTC, dispatch, issue, execution, and completion stages; those distinctions matter for CPI attribution and should not be collapsed by documentation tooling.

## Test/Build Signals

Useful signals include JSON validity, successful generation of all 101 aliases, and expression-resolution tests for every Power10 metric that references a pipeline event. Runtime validation should compare basic counters such as `PM_FLUSH`, `PM_BR_FIN`, `PM_LSU_FIN`, `PM_VSU_FIN`, and stall totals against expected nonzero behavior on suitable workloads.
