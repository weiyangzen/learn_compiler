# Research: sources/linux/include/trace/events/clk.h

## Purpose
This header defines the `clk` trace system for common clock framework operations. It records enable/disable, prepare/unprepare, rate changes, parent changes, phase changes, duty-cycle changes, and rate request evaluation.

## Important APIs/Data Structures
Event classes include `clk`, `clk_rate`, `clk_rate_range`, `clk_parent`, `clk_phase`, `clk_duty_cycle`, and `clk_rate_request`. Events cover operation start and completion pairs such as `clk_enable`/`clk_enable_complete`, `clk_set_rate`/`clk_set_rate_complete`, `clk_set_parent`/`clk_set_parent_complete`, plus min/max/range and rate request start/done.

## Control Flow
Call sites pass `struct clk_core`, parent `struct clk_core`, `struct clk_duty`, or `struct clk_rate_request`. Fast assignments snapshot clock names, parent names, rates, min/max constraints, phase, duty numerator/denominator, and best parent rate.

## Dependencies
It includes `linux/tracepoint.h` and forward-declares `struct clk_core`. It relies on clock framework internals and `clk_hw_get_name()` for rate-request parent names.

## Integration Points
Clock framework code uses the generated `clk:*` events to inspect clock tree mutations, failed or successful rate negotiations, and hardware-state transitions.

## Risks
Names must remain valid during assignment. Rate request events use optional core and parent pointers and convert NULLs to `"none"`, so consumers must treat that as an explicit absent object.

## Test/Build Signals
Signals include event generation with clock internals, start/done pairs appearing around operations, and trace output containing clock names, requested rates, parent names, phase, duty, and rate constraints.
