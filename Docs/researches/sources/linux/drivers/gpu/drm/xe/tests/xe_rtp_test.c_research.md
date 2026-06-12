# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_rtp_test.c

## Purpose
This KUnit file validates RTP rule processing and conversion of RTP entries into register save/restore entries.

## Important APIs/Data Structures
It defines test register constants, `struct rtp_to_sr_test_case`, `struct rtp_test_case`, match helpers `match_yes()` and `match_no()`, case arrays `rtp_to_sr_cases` and `rtp_cases`, and test functions `xe_rtp_process_to_sr_tests()` and `xe_rtp_process_tests()`.

## Control Flow
The RTP-to-SR tests initialize a register save/restore table, enable active tracking, process entries, iterate the xarray of SR entries, and compare active masks, set/clear bits, register type, entry count, and error count. General RTP tests process rule-only entries and validate active tracking semantics, including OR grouping.

## Dependencies
It depends on KUnit, DRM KUnit helpers, xarray, fake Xe device initialization, register definitions, RTP APIs, and register save/restore tables.

## Integration Points
The suite runs as a normal KUnit suite and protects workarounds/OOB rules and register programming paths that use RTP entries.

## Risks
RTP rule syntax is macro-heavy; invalid OR placement and conflicting register actions are explicitly tested because they can silently produce wrong register programming. MCR versus regular versus masked register type conflicts are a key risk.

## Test/Build Signals
Suite name is `xe_rtp`. Passing signals include expected active bitmasks, SR coalescing, conflict error counts, and correct handling of rule-only active tracking.
