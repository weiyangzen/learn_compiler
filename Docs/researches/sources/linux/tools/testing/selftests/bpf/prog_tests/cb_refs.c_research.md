# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cb_refs.c

## Purpose
Tests verifier diagnostics for invalid callback reference handling by selectively loading programs from the `cb_refs` skeleton.

## Important APIs/data structures
Uses `cb_refs.skel.h`, a large verifier log buffer passed through `bpf_object_open_opts`, an expectation table of program names and expected verifier log substrings, `bpf_object__find_program_by_name`, `bpf_program__set_autoload`, and `bpf_prog_test_run_opts` with `pkt_v4`.

## Control flow
`test_cb_refs()` iterates the table, opens a fresh skeleton with verifier logging enabled, enables one target program, asserts skeleton load fails, optionally test-runs if it unexpectedly loads, then verifies the verifier log contains the expected diagnostic substring.

## Dependencies
Depends on generated skeleton program names and verifier behavior for callback reference lifetime rules. It also includes `network_helpers.h`, though the user-space harness mainly drives loading.

## Integration points
Integrates verifier regression coverage into the prog_tests runner using skeleton autoload control.

## Risks
Program names in the table must match skeleton symbols. Verifier diagnostic text changes can fail the substring checks even when rejection remains correct.

## Test/build signals
Pass signals are successful skeleton open, program lookup/autoload, failed load for each invalid program, and verifier log text containing the expected callback-reference error.
