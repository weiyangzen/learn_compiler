# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/unpriv_bpf_disabled.c

## Purpose
This file verifies behavior when unprivileged BPF is disabled: already-created/pinned BPF resources should remain usable in limited ways, while privileged creation, ID lookup, query, and BTF load operations should fail without capabilities.

## Important APIs/data structures
The main entry point is `test_unpriv_bpf_disabled()`. Positive coverage lives in `test_unpriv_bpf_disabled_positive()`, negative coverage in `test_unpriv_bpf_disabled_negative()`. It uses generated `test_unpriv_bpf_disabled.skel.h`, pinned map paths under `/sys/fs/bpf/unpriv_bpf_disabled_*`, perf and ring buffer callbacks, capability helpers, sysctl helpers, BTF construction APIs, and BPF object/link/map/prog ID APIs.

## Control flow
The test opens/loads the skeleton, sets `test_pid`, pins seven maps, lowers `perf_event_paranoid`, sets `/proc/sys/kernel/unprivileged_bpf_disabled` to disabled mode `2` when possible, records the loaded program ID, opens a software perf event, attaches the skeleton, then disables effective capabilities. The positive subtest creates perf/ring buffers, consumes emitted values, opens pinned maps, updates/lookups/deletes supported map entries, and creates a perf-event link. The negative subtest attempts program load, map create, get-fd-by-id, get-next-id, program query, and BTF load operations and expects `-EPERM`. Cleanup restores caps/sysctls, unlinks pinned maps, closes perf FD, and destroys the skeleton.

## Dependencies
Dependencies include root or equivalent initial privileges, writable sysctls, bpffs at `/sys/fs/bpf`, perf event support, capability manipulation, generated skeleton support, and libbpf map/prog/link/BTF APIs.

## Integration points
The file integrates global kernel sysctls with BPF capability enforcement. It also tests that pinned objects and event buffers remain usable after capabilities are dropped, while creation/enumeration paths remain blocked.

## Risks
The test mutates global sysctls and must restore them. If `unprivileged_bpf_disabled` is permanently set to `1`, the file treats that as acceptable but cannot freely change it. Pinned path collisions or stale pins can affect setup. `link_fd` cleanup uses `if (link_fd)` even though `-1` is truthy, but the close only happens after a successful positive assertion path assigns a positive FD.

## Test/build signals
Pass requires correct sysctl setup/restoration, successful pinned-map interactions and buffer consumption in the positive subtest, and `-EPERM` for all negative unprivileged operations.
