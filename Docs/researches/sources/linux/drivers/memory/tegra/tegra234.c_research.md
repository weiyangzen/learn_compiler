# Research: sources/linux/drivers/memory/tegra/tegra234.c

## Purpose
This file provides Tegra234 memory-controller SoC data and interconnect bandwidth-manager glue. It enumerates MC clients with stream IDs and BPMP bandwidth-manager IDs, wires ICC callbacks, defines interrupt masks, and exports `tegra234_mc_soc`.

## Important APIs and Data Structures
- `tegra234_mc_clients[]` maps Tegra234 memory client IDs to names, BPMP IDs, ICC traffic type, stream IDs, and SID override/security registers.
- `tegra234_mc_icc_set()` sends `MRQ_BWMGR_INT` requests to BPMP firmware to calculate/set bandwidth and MC floor values.
- `tegra234_mc_icc_aggregate()` aggregates ICC bandwidth requests and scales CPU-cluster peak bandwidth by channel count.
- `tegra234_mc_icc_get_init_bw()` initializes ICC nodes with zero bandwidth.
- `tegra234_mc_icc_ops` hooks xlate, aggregate, get, and set callbacks into common Tegra MC ICC code.
- `tegra234_mc_intmasks[]` enables route sanity, generalized carveout, MTS, SEC, VPR, security-violation, and EMEM decode interrupts.
- `tegra234_mc_soc` declares 40-bit addressing, 16 channels, carveout count, shared register layout, IRQ handlers, and ICC operations.

## Control Flow
The common MC driver probes with `tegra234_mc_soc`, creates ICC nodes from the client table, and registers interrupt masks. When a consumer calls `icc_set_bw()`, common ICC code invokes `tegra234_mc_icc_aggregate()` and then `tegra234_mc_icc_set()`. The set callback skips initial self-links and unsupported firmware paths, fills a BPMP bandwidth-manager request, and transfers it to firmware.

## Dependencies
- Includes `soc/tegra/mc.h`, Tegra234 memory bindings, Linux interconnect APIs, Tegra ICC helpers, and BPMP firmware APIs.
- Uses local `mc.h` for common Tegra MC structures and helpers.
- Depends on BPMP firmware support for `MRQ_BWMGR_INT` and `CMD_BWMGR_INT_CALC_AND_SET`.

## Integration Points
- Device-tree memory-client references must match the binding IDs used in `tegra234_mc_clients[]`.
- Interconnect consumers route bandwidth through the MC provider and BPMP firmware.
- SID override/security register data integrates with stream-ID programming for clients.
- Shared Tegra186 MC ops and Tegra30 IRQ handlers are reused by the exported SoC descriptor.

## Risks
- BPMP IDs and traffic types must be correct; wrong mapping sends bandwidth votes to the wrong firmware client.
- If `mc->bpmp` is missing while bandwidth-manager MRQs are supported, ICC set fails with `-ENOENT`.
- CPU-cluster channel scaling is hard-coded for cluster IDs 0-2 in this file.
- Firmware negative return codes are collapsed to `-EINVAL`, which may obscure specific BPMP failures.

## Test and Build Signals
- Build signal is successful compilation with Tegra234 binding and BPMP MRQ definitions.
- Runtime signals include registered ICC provider, successful `icc_set_bw()` calls, and no BPMP transfer errors in logs.
- Interrupt testing should verify MC decode/security/carveout faults are logged through the shared handlers.
