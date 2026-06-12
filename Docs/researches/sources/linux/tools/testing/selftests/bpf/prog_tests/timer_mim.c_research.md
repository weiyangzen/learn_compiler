# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/timer_mim.c

## Purpose
This file validates BPF timers stored in an inner map of a map-in-map arrangement and verifies rejection of an invalid timer-in-map-in-map program.

## Important APIs/data structures
The main runtime helper is `timer_mim()`, invoked by `serial_test_timer_mim()`. It uses generated skeletons `timer_mim.skel.h` and `timer_mim_reject.skel.h`, skeleton BSS counters `cnt`, `err`, and `ok`, and map handles `inner_htab` and `outer_arr`.

## Control flow
The serial test first suppresses libbpf printing, attempts to open/load the reject skeleton, and expects that to fail. It then opens and loads the valid skeleton, skipping `EOPNOTSUPP`. `timer_mim()` attaches, runs `test1`, detaches, polls until the callback counter increases, verifies no errors and expected `ok` bits, closes the inner map FD, deletes the inner map from the outer array, then polls to verify callbacks stop.

## Dependencies
Dependencies include libbpf skeleton lifecycle APIs, BPF map deletion through `bpf_map__delete_elem()`, timer support, and generated valid/reject skeletons.

## Integration points
The file integrates verifier-negative coverage (`timer_mim_reject`) with runtime map-in-map timer behavior (`timer_mim`). The `serial_test_` prefix indicates the selftest runner should not run this concurrently with conflicting timer/map tests.

## Risks
The test relies on timing loops around a fast timer interval; slow scheduling may need several iterations, while callback leakage after map deletion indicates a resource lifetime bug. Closing the inner map FD before deleting the outer entry is intentional and should not be reordered without understanding ownership semantics.

## Test/build signals
A pass requires reject skeleton load failure, valid skeleton load/attach/test-run success, increasing `cnt` before deletion, stable `cnt` after deletion, `err == 0`, and `ok == 3`.
