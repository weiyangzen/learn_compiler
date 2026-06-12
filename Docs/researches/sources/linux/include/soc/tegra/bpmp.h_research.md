# Research: sources/linux/include/soc/tegra/bpmp.h

## Purpose

This header exposes the Linux-side Tegra BPMP transport and service-provider interface. It defines the BPMP device state, mailbox/IVC channel wrappers, public message-transfer APIs, MRQ callback registration, and optional initialization hooks for BPMP-backed clocks, resets, powergates, and debugfs.

## Important APIs/data structures

- `struct tegra_bpmp_soc`: SoC-specific channel layout, operation table, and reset count descriptor.
- `struct tegra_bpmp_mb_data`: packed mailbox frame header with `code`, `flags`, and `MSG_DATA_MIN_SZ` payload bytes from the ABI header.
- `tegra_bpmp_mb_read/write/read_field/write_field`: `iosys_map` helpers for copying mailbox payloads and accessing packed fields.
- `struct tegra_bpmp_channel`: one BPMP transport channel with input/output maps, completion, optional IVC object, and channel index.
- `struct tegra_bpmp_mrq`: registered inbound MRQ handler entry.
- `struct tegra_bpmp`: core BPMP device state, including mailbox client, atomic and threaded channels, MRQ handler list, clock/reset/genpd/debugfs state, and suspend flag.
- `struct tegra_bpmp_message`: caller-facing MRQ transfer descriptor with transmit and receive buffers plus flags such as `TEGRA_BPMP_MESSAGE_RESET`.
- Public functions: `tegra_bpmp_get()`, `tegra_bpmp_get_with_id()`, `tegra_bpmp_put()`, `tegra_bpmp_transfer()`, `tegra_bpmp_transfer_atomic()`, `tegra_bpmp_mrq_return()`, `tegra_bpmp_request_mrq()`, `tegra_bpmp_free_mrq()`, and `tegra_bpmp_mrq_is_supported()`.

## Control flow

Clients obtain a BPMP handle from a device, populate `struct tegra_bpmp_message` with an MRQ ID and tx/rx buffers, and call either sleeping or atomic transfer. The implementation selects an available channel, writes the ABI payload into mapped mailbox or IVC memory, notifies BPMP, waits or polls for completion, then copies the response and status back to the caller.

Inbound BPMP-originated MRQs are handled through `tegra_bpmp_handle_rx()`. Drivers register handlers by MRQ number with `tegra_bpmp_request_mrq()`, return responses with `tegra_bpmp_mrq_return()`, and unregister with `tegra_bpmp_free_mrq()`. Optional init functions attach BPMP subproviders for clocks, resets, powergates, and debugfs when their Kconfig options are enabled.

## Dependencies

The header depends on Linux mailbox, completion, semaphore, spinlock/list infrastructure, `iosys_map`, generic PM domains, reset controller, device model types, and `bpmp-abi.h`. It also references Tegra IVC channels through `struct tegra_ivc` and relies on Kconfig guards including `CONFIG_TEGRA_BPMP`, `CONFIG_CLK_TEGRA_BPMP`, `CONFIG_RESET_TEGRA_BPMP`, `CONFIG_SOC_TEGRA_POWERGATE_BPMP`, and `CONFIG_DEBUG_FS`.

## Integration points

BPMP service drivers use this as the common transport layer for firmware-mediated clock, reset, power-domain, debugfs, and platform services. The memory-controller header keeps a `struct tegra_bpmp *` for BPMP bandwidth-manager MRQs. Device-tree matched BPMP platform code fills `struct tegra_bpmp_soc` channel descriptors. Consumers can compile on non-BPMP kernels because the public functions degrade to `-ENODEV`, `false`, or no-op stubs.

## Risks

Channel allocation, busy tracking, completions, and atomic transfers are concurrency-sensitive. Callers must provide tx/rx buffer sizes that match the ABI payload, otherwise firmware can reject the message or the client can misinterpret data. Stub behavior can hide missing Kconfig dependencies until runtime if callers do not check `ERR_PTR` and return codes. Inbound MRQ handlers must respond on the same channel and must not outlive their registered data.

## Test/build signals

Build coverage comes from `CONFIG_TEGRA_BPMP` plus optional BPMP clock, reset, powergate, and debugfs configs, and from all clients that include the header while BPMP is disabled. Runtime signals include successful BPMP probe, working `MRQ_PING`/ABI queries, initialized clock/reset/genpd providers, no channel timeout logs, and correct behavior across suspend/resume when `bpmp->suspended` affects transfers.
