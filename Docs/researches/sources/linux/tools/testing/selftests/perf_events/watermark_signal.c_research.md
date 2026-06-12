# Research: sources/linux/tools/testing/selftests/perf_events/watermark_signal.c

## Purpose
Tests SIGIO delivery for a perf event configured with watermark wakeups and context-switch records.

## Important APIs/Data Structures
Uses global `sigio_count`, handler `handle_sigio()`, `struct perf_event_attr`, `struct perf_event_mmap_page`, and a single kselftest `TEST(watermark_signal)`.

## Control Flow
The test installs a SIGIO handler, forks a child that stops, sleeps, stops again, opens a disabled dummy software perf event against the child, configures async notification with `FASYNC`, `F_SETOWN`, and `F_SETSIG`, mmaps the perf buffer, enables the event, continues the child, and expects SIGIO to interrupt `waitpid()`.

## Dependencies
Depends on `perf_event_open`, software dummy events, async file notification, signals, fork/wait synchronization, mmap, and kselftest harness macros.

## Integration Points
Validates perf ring-buffer wakeup notification through the normal signal delivery path.

## Risks
The code checks `p == NULL` after `mmap()` even though failure is `MAP_FAILED`, so a failed mmap may not be handled as intended. Signal timing and perf permissions can affect reliability.

## Test/Build Signals
The main pass condition is `sigio_count >= 1` after the child is continued. Cleanup kills the child, unmaps, closes the fd, and restores the previous SIGIO handler.
