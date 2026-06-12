# Research: sources/linux/tools/perf/tests/hists_link.c

## Purpose
This file tests matching and linking histogram entries across multiple events. It verifies that common entries pair correctly and that linking inserts dummy pair entries where one histogram lacks an entry present in the other.

## Important APIs/data structures
The key data structures are `struct evlist`, `struct evsel`, `struct hists`, `struct hist_entry`, and local `struct sample` arrays split into common and per-event sample sets. Important APIs include `hists__add_entry()`, `hists__collapse_resort()`, `hists__match()`, `hists__link()`, `hist_entry__has_pairs()`, and rbtree traversal helpers.

## Control flow
The test creates `cpu-clock` and `task-clock`, initializes the fake machine, sets sorting, and populates both hists with five common samples plus five distinct samples. It collapses each histogram, validates that only common samples were matched by `hists__match()`, then runs `hists__link()` and validates dummy-pair counts and pairing coverage for leader and non-leader hists.

## Dependencies
It depends on the hists fixture, perf parser utilities, machine resolution, histogram rbtree storage, map/thread reference helpers, and sorting setup.

## Integration points
This exercises behavior needed by multi-event perf report views where entries from different events are aligned for side-by-side comparison.

## Risks
The validation assumes two evsels and relies on one collapsed duplicate in the second event's fake samples. Changes to hist-entry identity, collapse keys, or pair representation can require updates to expected dummy counts.

## Test/build signals
Registered as `DEFINE_SUITE("Match and link multiple hists", hists_link)`. Failures report missing matched entries, unexpected dummy entries, unpaired entries in the secondary hists, or total count mismatches.
