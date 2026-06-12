# Research: sources/linux/drivers/firmware/samsung/exynos-acpm.c

## Purpose
This is the core Samsung Exynos ACPM protocol driver. It discovers ACPM shared-memory channel descriptors, manages mailbox-backed TX/RX queues, performs synchronous transfers, exposes a client handle, and registers ACPM child devices such as clocks.

## Important APIs/Data Structures
Key internal structures are `struct acpm_shmem`, `struct acpm_chan_shmem`, `struct acpm_queue`, `struct acpm_rx_data`, `struct acpm_chan`, `struct acpm_info`, and `struct acpm_match_data`. The primary exported APIs are `acpm_do_xfer()` and `devm_acpm_get_by_node()`. `struct acpm_handle` is embedded in `acpm_info` and populated with DVFS and PMIC operation tables.

## Control Flow
Probe maps the shared SRAM described by a `shmem` phandle, applies match-data offsets, initializes channels from firmware shared memory, installs operation pointers, stores driver data, registers a clocks platform device, and populates child devices. Channel initialization reads queue addresses and lengths, allocates response buffers per possible sequence number, initializes locks, and requests mailbox channels.

`acpm_do_xfer()` validates channel and buffer sizes, waits for queue space, assigns a unique nonzero sequence number, writes TX data to shared memory, advances TX front, rings the mailbox doorbell, and then waits for a response. The current implementation supports polling completion only: it drains RX queue entries, saves out-of-order responses by sequence number, copies the matching response to the caller, and clears sequence bitmap state.

## Dependencies
The driver depends on OF address parsing, IO memory accessors, Exynos mailbox messages, mailbox client APIs, polling helpers, device links, module references, and DVFS/PMIC helper files.

## Integration Points
Client drivers obtain handles with `devm_acpm_get_by_node()`, which creates a supplier device link and pins the module. The handle ops connect to ACPM DVFS and PMIC helpers. The driver matches `google,gs101-acpm-ipc` and registers a `gs101-acpm-clk` platform device.

## Risks
Interrupt completion is explicitly unsupported, so channels not marked for polling return `-EOPNOTSUPP`. Sequence numbers range 1..63 and depend on bitmap clearing; lost responses can block reuse until timeout. Shared-memory offsets are firmware-provided and trusted after DT mapping. Earlier suspected duplicate source lines are not present in the numbered local view, but merge artifacts in queue-drain logic would be high risk.

## Test/Build Signals
Build requires mailbox support and the ACPM composite object. Runtime signals include successful SRAM mapping, channel count discovery, mailbox channel acquisition, clock device registration, successful DVFS/PMIC transfers, and no timeout logs such as "TX queue is full" or "RX front can not keep up with TX front."
