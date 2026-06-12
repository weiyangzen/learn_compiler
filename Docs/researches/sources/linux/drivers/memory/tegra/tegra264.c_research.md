# Research: sources/linux/drivers/memory/tegra/tegra264.c

## Purpose
This file provides Tegra264 memory-controller SoC data, BPMP-backed interconnect bandwidth management, and Tegra264-specific interrupt/fault logging. It exports `tegra264_mc_soc` for the common Tegra MC driver.

## Important APIs and Data Structures
- `tegra264_mc_clients[]` maps memory client IDs to names, BPMP bandwidth-manager IDs from `tegra264-bwmgr.h`, and ICC traffic classes.
- Error-name tables describe hub, MC, and route-sanity fault types for logging.
- `tegra264_mc_icc_set()` sends bandwidth requests to BPMP firmware through `MRQ_BWMGR_INT`.
- `tegra264_mc_icc_aggregate()` accumulates average bandwidth and max peak bandwidth when bandwidth-manager MRQs are supported.
- `mcf_log_fault()` decodes MC fabric faults, fault addresses, client IDs, security/read-write state, and type descriptions.
- `hub_log_fault()` decodes hub and hubc faults and maps status client IDs back to MC client names.
- IRQ handlers cover MCF, display/system/vision/UPHY/top hubs, SBS, and per-channel interrupts.
- `tegra264_mc_regs`, `tegra264_mc_intmasks[]`, and `tegra264_mc_soc` define register layout, enabled interrupts, channel settings, address masks, and common ops.

## Control Flow
Probe-time common code consumes `tegra264_mc_soc`, installs interrupt masks, and registers ICC operations. ICC bandwidth requests call the aggregate and set callbacks, which skip self-links and unsupported firmware paths before transferring a BPMP request. Interrupt dispatch uses `tegra264_mc_irq_handlers[]`: MCF and hub handlers inspect global status, iterate slices/hubs with set bits, decode detailed status/address registers, log faults, and clear interrupt status.

## Dependencies
- Includes Tegra264 memory bindings, Linux interconnect and OF APIs, Tegra ICC helpers, BPMP APIs, `soc/tegra/mc.h`, local `mc.h`, and `tegra264-bwmgr.h`.
- Depends on common Tegra MC channel read/write helpers and error status definitions.
- Depends on BPMP firmware support for bandwidth-manager MRQs.

## Integration Points
- Device-tree binding IDs must match `tegra264_mc_clients[]`.
- ICC consumers use this file through common Tegra MC interconnect registration.
- BPMP firmware receives client bandwidth/floor votes keyed by `bpmp_id`.
- Fault handling integrates with Linux IRQ registration via the common MC driver and exposes detailed ratelimited logs.

## Risks
- Fault decoding is register-layout sensitive; wrong masks or offsets can log misleading clients or addresses.
- MCF slice iteration treats slice indexes greater than 4 as invalid; hardware layout changes require updating this bound.
- BPMP bandwidth-manager IDs must stay synchronized with firmware.
- Unsupported `bwmgr_mrq_supported` paths silently ignore bandwidth aggregation/set operations, which is intentional but can hide missing firmware support during bring-up.

## Test and Build Signals
- Build signal is successful compilation with Tegra264 bindings and BPMP definitions.
- Runtime ICC signal is successful `icc_set_bw()` with no BPMP transfer errors.
- Interrupt/fault validation should trigger representative MCF, hub, SBS, and channel errors and confirm logs identify client, address, and fault type.
