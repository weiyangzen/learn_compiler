# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_ldsx_insn.c

## Purpose
This file tests signed narrow load instruction behavior in BPF, including map/probed memory loads and sign extension of context members.

## Important APIs/data structures
It uses `test_ldsx_insn` skeleton programs selected by autoload: `rdonly_map_prog`, `map_val_prog`, `test_ptr_struct_arg`, `_getsockopt`, and `_tc`. It uses `trigger_module_test_read()`, cgroup attach for getsockopt, `bpf_prog_test_run_opts()` with `pkt_v4`, and BSS fields such as `done1`, `ret1`, `int_member`, `set_optlen`, `set_retval`, and `set_mark`.

## Control flow
`test_ldsx_insn()` dispatches three subtests. Each opens the skeleton, skips if `rodata->skip` is set, selectively enables one program group, loads, attaches or test-runs it, and checks BSS results. The getsockopt test joins a cgroup and triggers the hook with a socket option read.

## Dependencies
Dependencies include `test_progs.h`, `network_helpers.h`, cgroup helpers from the broader test framework, packet fixture `pkt_v4`, and `test_ldsx_insn.skel.h`.

## Integration points
The test bridges verifier instruction semantics with runtime hook contexts: module-test read, cgroup getsockopt, and TC packet test-run.

## Risks
The `rodata->skip` path indicates kernel or target feature sensitivity. Incorrect cleanup of cgroup/socket resources would affect later tests, though labels close them on normal exits.

## Test/build signals
Pass signals include successful skeleton load/attach/test-run and exact negative values preserved through sign extension (`-1` and `-2`) in BSS.
