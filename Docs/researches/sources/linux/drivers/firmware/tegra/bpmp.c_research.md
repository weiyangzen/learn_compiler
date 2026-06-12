# Research: sources/linux/drivers/firmware/tegra/bpmp.c

## Purpose
This is the generic NVIDIA Tegra BPMP firmware driver. It exposes BPMP lookup helpers, implements MRQ request/response transfer paths, handles incoming firmware requests, initializes BPMP child services such as clocks/resets/power domains/debugfs, and selects SoC-specific transport ops.

## Important APIs and Data Structures
Public APIs include `tegra_bpmp_get_with_id()`, `tegra_bpmp_get()`, `tegra_bpmp_put()`, `tegra_bpmp_transfer_atomic()`, `tegra_bpmp_transfer()`, `tegra_bpmp_mrq_return()`, `tegra_bpmp_request_mrq()`, `tegra_bpmp_free_mrq()`, and `tegra_bpmp_mrq_is_supported()`. Core structures are defined in `soc/tegra/bpmp.h`; this file manipulates `struct tegra_bpmp`, `struct tegra_bpmp_channel`, `struct tegra_bpmp_message`, and registered `struct tegra_bpmp_mrq` handlers.

## Control Flow
Device consumers resolve the BPMP provider through the `nvidia,bpmp` phandle helpers. Outgoing atomic transfers use the dedicated TX channel under `atomic_tx_lock`, ring the doorbell, busy-wait for response readiness, and read/ack the response. Sleepable transfers reserve a threaded channel with a semaphore and bitmap, write the request, ring the doorbell, wait on the channel completion, then read/ack and release the channel. Incoming BPMP requests are dispatched by MRQ number and returned through `tegra_bpmp_mrq_return()`.

Probe allocates BPMP state, selects SoC data from the OF match, initializes channels through SoC ops, registers the PING MRQ handler, pings firmware, queries the firmware tag, populates child devices, initializes clocks/resets/powergates based on DT properties, and initializes debugfs. Suspend marks the device suspended; resume clears the flag and delegates to SoC ops when available.

## Dependencies
The core depends on the SoC-specific ops declared in `bpmp-private.h`, BPMP ABI MRQ definitions, mailbox/IVC backing through transport files, OF phandles, platform devices, completions, semaphores, spinlocks, and Tegra clock/reset/powergate integration helpers.

## Integration Points
Other Tegra drivers call the exported BPMP APIs to issue MRQs or register MRQ handlers. Child subsystems under the BPMP DT node are populated with `of_platform_default_populate()`. Optional clock, reset, power-domain, and debugfs initialization attaches BPMP firmware services to standard Linux frameworks.

## Risks
Atomic transfers require IRQs disabled, while sleepable transfers reject IRQ-disabled context. Message validation enforces `MSG_DATA_MIN_SZ` and non-null buffers for nonzero sizes. If `tegra_bpmp_ring_doorbell()` fails after a threaded channel is marked busy, callers can receive an error while the channel allocation state remains sensitive to later RX handling. Suspend handling returns `-EAGAIN` unless a caller explicitly requests reset behavior. MRQ handler registration does not reject duplicate MRQ numbers.

## Test and Build Signals
Runtime signals include successful BPMP ping, firmware tag log, working phandle lookup, successful threaded and atomic MRQs, incoming PING handling, child device population, and framework initialization when the DT node advertises clock/reset/power-domain cells. Build tests should cover Tegra210 and Tegra186-family SoC descriptors plus configurations with and without debugfs.
