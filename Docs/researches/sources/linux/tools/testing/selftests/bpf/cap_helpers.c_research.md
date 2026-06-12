# Research: sources/linux/tools/testing/selftests/bpf/cap_helpers.c

## Purpose
Implements effective capability enable/disable helpers without depending on libcap headers.

## Important APIs/data structures
Implements `cap_enable_effective(caps, old_caps)` and `cap_disable_effective(caps, old_caps)` using `_LINUX_CAPABILITY_VERSION_3` data arrays.

## Control flow
Each function calls `capget`, optionally records current effective capabilities, modifies the lower and upper 32-bit effective masks, and calls `capset` only if a change is needed.

## Dependencies
Includes `cap_helpers.h`, directly declares `capget` and `capset`, and uses errno conventions.

## Integration points
Selftests can temporarily adjust `CAP_BPF`, `CAP_PERFMON`, or other capabilities and restore using the returned old mask.

## Risks
Only effective capabilities are changed; permitted/inheritable sets are not expanded. Calls fail when the process lacks permission to enable requested caps.

## Test/build signals
Success returns 0; failures return negative errno.
