# Research: sources/linux/tools/perf/util/term.c

## Purpose
Provides terminal helpers for perf's interactive modes, especially terminal sizing and quiet/raw-ish input setup.

## Important APIs/Data Structures
- Primary symbols visible in this file: termios, get_term_dimensions(), set_term_quiet_input().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
The code asks the TTY for dimensions with ioctl, falls back to environment variables, then to 80x24; quiet input snapshots the old termios state and disables canonical echo.

## Dependencies
- Direct includes observed in the file: "term.h", <stdlib.h>, <termios.h>, <unistd.h>, <sys/ioctl.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used by TUI/top-like paths that need stable screen dimensions and non-echoing key handling.

## Risks
Non-TTY execution and missing COLUMNS/LINES must retain sane fallbacks; callers must restore the saved termios state.

## Test/Build Signals
- Build with termios support and manually check top/TUI behavior in a TTY, redirected stdin/stdout, and environments with overridden COLUMNS/LINES.
- Review build matrix coverage because this file contains preprocessor-gated paths.
