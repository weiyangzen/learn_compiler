# Research: sources/linux/tools/testing/shared/trace/events/maple_tree.h

## Purpose
Stubs maple tree tracepoint macros for userspace testing.

## Important APIs/Data Structures
Defines `trace_ma_op`, `trace_ma_read`, and `trace_ma_write` macros.

## Control Flow
Kernel maple tree code can invoke trace macros, but in userspace tests they expand to no-op or lightweight placeholders.

## Dependencies
No external dependencies shown.

## Integration Points
Satisfies tracepoint includes when compiling `lib/maple_tree.c` through `maple-shim.c`.

## Risks
Trace behavior is not tested, so tracepoint regressions are outside this harness.

## Test/Build Signals
Maple tree shim compilation validates that all needed trace macros are present.
