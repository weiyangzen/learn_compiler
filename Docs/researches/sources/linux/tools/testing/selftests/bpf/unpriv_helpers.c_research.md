# Research: sources/linux/tools/testing/selftests/bpf/unpriv_helpers.c

## Purpose
`unpriv_helpers.c` determines whether unprivileged BPF verifier tests should be disabled. It combines the kernel `unprivileged_bpf_disabled` sysctl with CPU mitigation status from kernel config and command line.

## Important APIs/data structures
The only public API is `get_unpriv_disabled()`. Internal helpers are `open_config()`, `config_contains()`, `cmdline_contains()`, and `get_mitigations_off()`. `UNPRIV_SYSCTL` names `/proc/sys/kernel/unprivileged_bpf_disabled` through the header.

## Control flow
`get_unpriv_disabled()` first reads the sysctl; if it is set or unreadable, unprivileged tests are disabled. If the sysctl allows unprivileged BPF, it checks whether CPU mitigations are off by scanning `/proc/cmdline` for `mitigations=off` and, if absent, checking compressed kernel config for `CONFIG_CPU_MITIGATIONS=y`. Unknown mitigation status also disables unprivileged tests.

## Dependencies
It depends on zlib `gzFile` APIs for `/boot/config-<release>` or `/proc/config.gz`, `uname()`, `/proc/cmdline`, `/proc/sys`, and standard POSIX file operations.

## Integration points
`test_verifier.c` uses this helper to decide whether to run unprivileged verifier variants. It encapsulates policy that some unprivileged tests rely on Spectre mitigations being enabled.

## Risks
`config_contains()` loops until it finds a matching line or an error; at EOF, zlib error handling must behave as expected or it reports failure. `cmdline_contains()` uses `strncmp(c, pat, strlen(c))`, comparing only token length and potentially treating prefixes unexpectedly. Missing kernel config causes conservative disabling, reducing coverage.

## Test/build signals
Build requires zlib. Runtime diagnostics include failed config/sysctl/cmdline opens and a warning when mitigation status cannot be determined. Callers show skipped or aborted unprivileged tests based on the boolean result.
