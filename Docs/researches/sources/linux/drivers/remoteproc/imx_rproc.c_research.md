# Research: sources/linux/drivers/remoteproc/imx_rproc.c

## Purpose
This file implements the generic NXP i.MX Cortex-M remoteproc driver used across multiple i.MX SoCs. It manages firmware loading, address translation, mailbox signaling, attach/detach of already running cores, power-domain setup, boot-mode detection, SCU/SM/SMC/MMIO lifecycle operations, and reserved-memory carveouts for M4/M7 style remote processors.

## Important APIs/data structures
`struct imx_rproc` is the driver state and stores syscon/regmap handles, optional GPR regmap, `struct rproc`, `struct imx_rproc_dcfg`, mapped memories, clock, mailbox channels, workqueue, optional loaded resource table, SCU IPC ownership data, PM-domain list, platform ops, and flags. `struct imx_rproc_mem` tracks mapped ATT and reserved-memory ranges. SoC ATT arrays describe device-to-system address mappings and ownership flags such as `ATT_OWN`, `ATT_IOMEM`, and per-core masks.

## Control flow
Probe allocates the rproc, gets match data, maps ATT-owned memory and reserved memory with `imx_rproc_addr_init()`, creates the workqueue, detects whether the core is off or already running, initializes mailbox channels early enough to handle probe deferral, and registers the rproc. Prepare registers reserved-memory carveouts except vdev/rsc-table regions and invokes platform-specific prepare. Start initializes mailboxes, then calls platform start ops. Stop calls platform stop ops and frees mailboxes. Attach initializes mailboxes without booting, while detach delegates to platform detach and may refuse if Linux owns the SCU resource.

## Dependencies
The driver depends on remoteproc core, ELF loader helpers, mailbox, clk, syscon/regmap, reserved-memory APIs, PM domains, reboot/sys-off, workqueues, Arm SMCCC, NXP SCU firmware APIs, and SCMI i.MX protocol support. Shared declarations come from `imx_rproc.h`.

## Integration points
`imx_rproc_ops` provides remoteproc callbacks for prepare, attach, detach, start, stop, kick, address translation, ELF load, resource-table parsing, loaded resource-table lookup, sanity check, and boot-address extraction. Device tree supplies compatible-specific `imx_rproc_dcfg`, syscon/GPR references, mailboxes, reserved memory, power domains, resource IDs, entry addresses, and firmware name. SCU notifier integration reports partition resets as watchdog crashes.

## Risks
The ATT lookup uses strict range comparisons and per-core filtering; off-by-one or wrong core-index data can make valid firmware addresses unmappable. Mailboxes are allocated both at probe and lifecycle transitions, so stale channel state can affect start/attach if cleanup is missed. Detect-mode behavior changes the rproc state to `RPROC_DETACHED` for already running cores, which can surprise code expecting a cold boot. System Manager LMM paths depend on Linux control permissions and may fail with `-EACCES`.

## Test/build signals
Useful build signals are clean compilation with MMIO, SCU, SMC, and SCMI-backed match data. Runtime signals include successful `devm_rproc_add()`, correct state detection (`OFFLINE` or `DETACHED`), firmware resource-table parsing, successful `rproc_da_to_va()` translations, mailbox kick delivery, attach/detach behavior, SCU partition reset crash reporting, and sys-off mailbox reinitialization without blocking.
