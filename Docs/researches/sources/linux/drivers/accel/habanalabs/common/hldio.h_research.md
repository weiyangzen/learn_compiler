# Research: sources/linux/drivers/accel/habanalabs/common/hldio.h

## Purpose
This header defines the public HLDIO interface and its build-time feature gating. It exposes direct-I/O entry points, P2P region/state structures, debugfs hooks, and stubbed fallbacks used when `CONFIG_HL_HLDIO` is not enabled.

## Important APIs and data structures
`struct hl_p2p_region` describes one published PCI P2P memory region: page array, virtual address, device physical address, BAR offset, size, and BAR index.

`struct hl_dio_stats` is a statistics container for total operations, successes, failures, transferred bytes, and last read size. The implementation file currently focuses more on flow control than on populating these counters.

`struct hl_dio` is the per-device HLDIO state bundle: region array `p2prs`, per-CPU in-flight I/O counters, number of regions, and an `io_enabled` flag.

When HLDIO is enabled, the header exports `hl_dio_ssd2hl`, `hl_p2p_region_init`, `hl_p2p_region_fini_all`, `hl_dio_start`, `hl_dio_stop`, initialization/finalization hooks, an ioctl hook, debugfs hooks, and `hl_device_supports_nvme`.

When HLDIO is disabled, the same API surface is preserved through inline stubs returning `-EOPNOTSUPP`, `-ENOTTY`, or no-ops, which keeps callers simple.

`hl_poll_timeout_condition` is a local polling macro used by HLDIO to wait on a condition with optional sleep and timeout handling.

## Control flow
This header does not contain runtime logic beyond simple inline stubs and the polling macro, but it defines the compile-time control flow for the feature:

- With `CONFIG_HL_HLDIO`, callers link against the real implementation in `hldio.c`.
- Without it, callers still compile and receive predictable "not supported" behavior from inline fallbacks.

The `hl_poll_timeout_condition` macro performs a memory barrier, checks the condition, tests timeout expiry, optionally sleeps with `usleep_range`, and returns `0` or `-ETIMEDOUT`.

## Dependencies
The header depends on kernel types and file abstractions from `linux/types.h`, `linux/fs.h`, `linux/seq_file.h`, `linux/ktime.h`, `linux/delay.h`, `linux/kernel.h`, and `linux/errno.h`.

It forward-declares `struct hl_device` and `struct file`, leaving full definitions to the common driver headers.

## Integration points
This header is the contract between generic Habanalabs lifecycle code and the optional HLDIO implementation. Any code that wants to start/stop direct I/O support, create P2P regions, or submit SSD-to-device transfers includes this header.

The stub section is an integration convenience point: higher-level code can call the HLDIO hooks unconditionally and let configuration determine behavior.

## Risks
The header currently declares interfaces such as `hl_hldio_init`, `hl_hldio_fini`, and `hl_hldio_ioctl` that are not implemented in the provided `hldio.c` subset. Within this subset, that is a signal that other translation units or future work are expected to complete the feature surface.

`struct hl_dio_stats` is exposed but not obviously exercised by the provided implementation, so API consumers should not assume the counters are wired.

The polling macro intentionally ignores its `hdev` argument except for signature compatibility. Callers expecting device-specific polling semantics beyond the condition expression will not get them here.

## Test and build signals
The strongest build signal is the dual-path API surface under `CONFIG_HL_HLDIO`. A successful build in both enabled and disabled configurations is important because the header intentionally changes from declarations to inline stubs.

Runtime support discovery is expected to go through `hl_device_supports_nvme` and the feature hooks returning `-EOPNOTSUPP` when disabled.
