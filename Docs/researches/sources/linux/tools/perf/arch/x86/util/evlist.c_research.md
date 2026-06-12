# Research: sources/linux/tools/perf/arch/x86/util/evlist.c

## Purpose

`evlist.c` implements x86-specific event-list ordering and required-event insertion for perf, with special handling for topdown slots and topdown metric events. It helps regroup events so topdown metrics have the required slots event and ordering on systems with perf metrics support.

## Important APIs and Data Structures

The exported functions are:

- `arch_evlist__cmp(const struct evsel *lhs, const struct evsel *rhs)`, an ordering comparator.
- `arch_evlist__add_required_events(struct list_head *list)`, an insertion hook that can add a missing topdown slots event.

The code operates on `struct evsel`, `struct evlist` list nodes through `core.node`, group leaders through `core.leader`, event insertion indexes through `core.idx`, and the `retire_lat` flag.

## Control Flow

`arch_evlist__cmp()` first checks whether perf metrics support exists and either side must be grouped. If so, topdown slots sort before other events. Topdown metric events can be moved forward when they are not already in the same group as the previous slots event. After topdown handling, retire-latency events are forced away from group leadership by sorting them later than non-retire-latency events. The final fallback is original insertion index order.

`arch_evlist__add_required_events()` scans the list. If a topdown slots event already exists, it returns without changes. If it finds a topdown metric but no slots event, it inserts a slots event after the scanned position by calling `topdown_insert_slots_event()`. If no metric exists, it does nothing.

## Dependencies

The file depends on generic `evlist`/`evsel` types, x86 topdown helper functions, and the local `evsel.h` declaration for `evsel__sys_has_perf_metrics()`. It also depends on list iteration macros and insertion behavior provided by the perf infrastructure.

## Integration Points

The comparator integrates with perf event regrouping and sorting before events are opened. The required-event hook integrates with parser or stat setup paths that build event lists: a user can request a topdown metric without explicitly requesting slots, and x86-specific code can add the required slots event.

The behavior must stay aligned with `evsel.c` error handling, because `arch_evsel__open_strerror()` reports specific topdown grouping constraints.

## Risks

Ordering is subtle because topdown events may be grouped, ungrouped, or split across groups. The comparator can change user-visible event order and group leadership, so incorrect comparisons can break counter scheduling.

The insertion index in `arch_evlist__add_required_events()` uses the scan count plus one. If list indexing or insertion semantics change, the required slots event may be placed incorrectly.

## Test/Build Signals

Build success confirms topdown and evsel helper APIs match. Runtime signals include perf stat topdown commands opening successfully, slots appearing before topdown metrics when needed, retire-latency events not becoming group leaders, and no duplicate slots insertion when the user already requested slots.
