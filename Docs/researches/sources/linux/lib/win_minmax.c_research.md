# Research: sources/linux/lib/win_minmax.c

## Purpose
`win_minmax.c` implements a constant-space running minimum/maximum tracker over a sliding time window. It maintains an approximate best value for streams such as RTT samples without storing all measurements in the window.

## Important APIs and Data Structures
- `minmax_running_max()` updates a `struct minmax` with a new measurement and returns the current windowed maximum.
- `minmax_running_min()` updates a `struct minmax` with a new measurement and returns the current windowed minimum.
- `minmax_subwin_update()` is the shared helper that ages the first, second, and third candidate samples.
- The implementation relies on `struct minmax` and `struct minmax_sample` from `linux/win_minmax.h`; each tracker stores three candidate samples in `m->s[]`.

## Control Flow
For both max and min tracking, a new best sample or a fully expired third sample resets the tracker through `minmax_reset()`. Otherwise the new measurement may replace the second or third candidate depending on whether it is better than those stored values. `minmax_subwin_update()` then advances subwindows: if the best sample is older than the full window, candidates shift left; if no replacement has arrived by one-quarter or one-half of the window, the helper records newer fallback candidates to bound error on monotonic input.

## Dependencies
The file depends on `linux/win_minmax.h` for tracker definitions and inline reset support, `linux/module.h` for exports, and kernel branch prediction helpers such as `unlikely()`.

## Integration Points
Consumers include kernel algorithms that need cheap windowed extrema, especially networking congestion-control or latency-estimation code. Callers own the tracker storage, choose the time unit and window size, and provide monotonically advancing timestamps compatible with unsigned subtraction.

## Risks
- The algorithm is approximate and assumes the three-candidate heuristic is acceptable for the caller.
- Timestamp wraparound is handled only insofar as unsigned subtraction remains meaningful for the chosen window.
- Callers must initialize/reset the tracker before normal updates; stale `m->s[]` contents would corrupt results.
- No locking is performed, so concurrent updates require caller-side synchronization.

## Test/Build Signals
- Build should export `minmax_running_max` and `minmax_running_min`.
- Tests should cover new best resets, second/third candidate replacement, quarter-window and half-window fallback selection, full-window aging, monotonic increasing/decreasing series, equal samples, and timestamp wrap near `u32` boundaries.
