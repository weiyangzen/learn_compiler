# Research: sources/linux/drivers/clocksource/timer-probe.c

## Purpose
This file is the generic early-boot timer probe dispatcher that walks the linker-collected `__timer_of_table` and invokes matching DT timer init functions.

## Important APIs/Data Structures
The central integration element is the external `__timer_of_table[]` populated by `TIMER_OF_DECLARE()` users. The file uses `for_each_matching_node_and_match()`, `of_init_fn_1_ret`, and `acpi_probe_device_table(timer)`.

## Control Flow
`timer_probe()` iterates over matching device-tree nodes, skips disabled nodes, calls each timer init function, tolerates `-EPROBE_DEFER`, and counts successful initializations. After DT probing it also asks ACPI timer tables to probe, then emits a critical error if no timer matched at all.

## Dependencies
It depends on the global linker section created by `TIMER_OF_DECLARE`, OF core APIs, ACPI timer probing, and the various timer drivers themselves.

## Integration Points
Every early timer driver in this subset that uses `TIMER_OF_DECLARE()` is indirectly orchestrated by this file.

## Risks
Ordering is inherited from the linker-collected match table rather than an explicit dependency graph, so drivers that rely on first-call versus later-call behavior are sensitive to how many nodes match and in what sequence they are visited.

## Test/Build Signals
The clearest runtime signal is whether `timer_probe()` reports no matching timers. Successful builds require the sentinel section and external table symbol to resolve correctly.
