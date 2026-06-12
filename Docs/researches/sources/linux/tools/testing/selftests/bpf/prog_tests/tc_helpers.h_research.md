# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tc_helpers.h

## Purpose
This header centralizes small helpers shared by TCX, TC link, TC option, and netkit BPF selftests. It provides common assertions for multi-program attachment counts, link ifindex discovery, and reset of skeleton-observed packet state.

## Important APIs/data structures
- `ifindex_from_link_fd()` uses `bpf_link_get_info_by_fd()` and returns `link_info.tcx.ifindex`.
- `__assert_mprog_count()` calls `bpf_prog_query()` for a target attach type and checks both returned count and success.
- `assert_mprog_count()` defaults to the `loopback` macro, which the includer may define before including this header.
- `assert_mprog_count_ifindex()` allows explicit interface checks.
- `tc_skel_reset_all_seen()` clears `struct test_tc_link` BSS state with `memset()`.

## Control flow
The helpers are inline and execute inside test cases. Count helpers call the kernel query API, assert the result, and do not return a value. `ifindex_from_link_fd()` returns `0` on failed link-info lookup, which lets callers assert that a removed device clears the link's ifindex.

## Dependencies
The header depends on `test_progs.h` and on the generated skeleton type `struct test_tc_link` being visible in translation units that call `tc_skel_reset_all_seen()`. It also relies on libbpf/kernel definitions for TCX link info and BPF attach targets.

## Integration points
The header is included by TCX link/option/netkit tests to keep count assertions consistent. It also defines a fallback loopback ifindex of `1` when a source file has not already defined `loopback`.

## Risks
Because the helpers assert internally and return little status, caller cleanup must still run after a failed assertion. `tc_skel_reset_all_seen()` is tied to the generated BSS layout of `test_tc_link`; using it with a different skeleton type would be invalid.

## Test/build signals
Build success verifies that users include compatible skeleton definitions where needed. Runtime success is visible through `count`, `prog_query`, and link-info assertions in the including tests.
