# Research: sources/gcc/libstdc++-v3/testsuite/util/io/prog_bar.cc

## Purpose
This source file implements the simple textual progress bar declared in `prog_bar.hpp`.

## Important APIs/Data Structures
- Implements `prog_bar::prog_bar(std::size_t, std::ostream&, bool)` and `prog_bar::inc()`.
- Uses `num_disp` from the class definition to control display width.
- Maintains `m_cur`, `m_max`, `m_cur_disp`, `m_r_os`, and `m_display`.

## Control Flow
- The constructor initializes counters and, if display is enabled, prints a row of `-` characters followed by a newline.
- `inc()` increments the logical progress counter and, when display is enabled, prints `*` markers while the scaled current progress crosses display thresholds.

## Dependencies
- Includes `util/io/prog_bar.hpp`.

## Integration Points
- Supports long-running PBDS performance tools that want minimal textual progress reporting.

## Risks
- If `m_max` is zero, the threshold expression in `inc()` would divide only by multiplication semantics but still represents undefined progress intent; callers should avoid zero-length bars.
- Output is immediate and unbuffered with `flush()`, which is appropriate for interactivity but noisy in batch logs.

## Test/Build Signals
- No direct tests in this file.
- Behavior is visible through emitted console output when integrated into performance tools.
