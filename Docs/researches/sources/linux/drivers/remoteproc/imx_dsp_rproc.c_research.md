# Research: sources/linux/drivers/remoteproc/imx_dsp_rproc.c

## Purpose
This file implements the remoteproc platform driver for NXP i.MX HiFi DSP cores. It handles SoC-specific reset/start/stop paths, DSP address translation, carveout registration, mailbox-based rpmsg signaling, optional firmware-ready handshakes, power-domain attachment, runtime PM, and a DSP-specific ELF segment loader that respects IRAM write restrictions.

## Important APIs/data structures
The main private state is `struct imx_dsp_rproc`, which owns the `struct rproc`, SoC configuration, clocks, reset control, mailbox channels, PM domains, SCU IPC handle, work item, completion, and readiness flags. `struct imx_dsp_rproc_dcfg` wraps the shared `struct imx_rproc_dcfg` address/control description with an optional reset callback. `struct fw_rsc_imx_dsp` is a vendor resource-table entry used by `imx_dsp_rproc_handle_rsc()` to disable the default firmware-confirmation wait when firmware advertises `FEATURE_SKIP_FW_CONFIRMATION`.

## Control flow
Probe selects match data, allocates an rproc with `imx_dsp_rproc_ops`, maps syscon or obtains reset/SCU resources depending on the platform ops, initializes clocks and PM domains, optionally requests mailboxes, and registers the rproc. During prepare, `imx_dsp_rproc_add_carveout()` registers ATT-owned memories and reserved-memory regions as carveouts and coredump segments, then enables runtime PM. Load optionally resets the DSP, clears carveouts while offline, and copies ELF PT_LOAD segments using 32-bit-safe `imx_dsp_rproc_memcpy()`/`imx_dsp_rproc_memset()`. Start delegates to the configured MMIO, reset-controller, or SCU start routine and waits for the RX doorbell unless firmware or module configuration says not to. Stop delegates to the matching stop routine and clears `REMOTE_IS_READY`.

## Dependencies
The driver depends on Linux remoteproc core, ELF helper APIs, mailbox, reset, clk, regmap/syscon, reserved memory, runtime PM, generic PM domains, and for some SoCs Arm SMCCC or NXP SCU firmware services. It shares `struct imx_rproc_att` and `struct imx_rproc_dcfg` from `imx_rproc.h`.

## Integration points
Integration with remoteproc happens through `imx_dsp_rproc_ops`: prepare/unprepare, start/stop, kick, load, parse_fw, handle_rsc, loaded resource-table lookup, sanity check, and boot-address extraction. Mailbox callbacks translate DSP messages into PM completions or virtqueue work; the doorbell callback sets readiness. Device tree provides compatible match data, memory regions, optional mailbox names, syscon/reset/SCU resources, clocks, and power domains.

## Risks
Address translation must match each SoC ATT table; an incorrect range can corrupt memory or prevent firmware loading. The custom IRAM copy path assumes 32-bit-aligned destinations and partial-word read/modify/write behavior. Handshake handling is sensitive to firmware resource-table correctness and mailbox availability. PM-domain and SCU ownership paths may leave Linux only attached to an already running DSP, limiting start/stop behavior.

## Test/build signals
Build coverage comes from compiling the remoteproc driver with the relevant i.MX, mailbox, PM domain, reset, and SCU options enabled. Runtime signals include successful rproc registration, ELF load without "bad phdr" errors, mailbox kick delivery, RX doorbell readiness before timeout, suspend/resume ACK completions, coredump segment registration, and clean stop without mailbox or PM-runtime imbalance warnings.
