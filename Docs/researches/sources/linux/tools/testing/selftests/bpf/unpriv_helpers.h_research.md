# Research: sources/linux/tools/testing/selftests/bpf/unpriv_helpers.h

## Purpose
`unpriv_helpers.h` exposes the minimal interface for deciding whether unprivileged BPF tests are disabled.

## Important APIs/data structures
It defines `UNPRIV_SYSCTL` as `kernel/unprivileged_bpf_disabled` and declares `bool get_unpriv_disabled(void)`.

## Control flow
There is no executable logic in this header. Consumers call `get_unpriv_disabled()` from `unpriv_helpers.c`.

## Dependencies
It includes `<stdbool.h>` and assumes callers link with the zlib-backed implementation.

## Integration points
`test_verifier.c` includes this header to gate unprivileged verifier runs. Other BPF selftests can reuse the same policy without duplicating sysctl/mitigation checks.

## Risks
The sysctl path is relative to `/proc/sys/`; callers must not treat `UNPRIV_SYSCTL` as an absolute filesystem path. The header exposes only a boolean, so callers cannot distinguish sysctl-disabled from mitigation-disabled or unknown status.

## Test/build signals
Build success confirms the declaration is visible. Runtime behavior is observed through caller skip/failure decisions.
