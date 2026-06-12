# Research: sources/linux/drivers/reset/tegra/reset-bpmp.c

## Purpose
Exposes Tegra BPMP-managed reset lines through the Linux reset-controller framework.

## Important APIs/Data Structures
Uses the `rstc` member embedded in `struct tegra_bpmp`. `tegra_bpmp_reset_common()` packages `mrq_reset_request` messages for the BPMP firmware.

## Control Flow
`tegra_bpmp_init_resets()` initializes the reset controller fields from the BPMP device and SoC reset count, then registers it. Reset, assert, and deassert operations all send `MRQ_RESET` messages with command codes `CMD_RESET_MODULE`, `CMD_RESET_ASSERT`, or `CMD_RESET_DEASSERT`; firmware nonzero return maps to `-EINVAL`.

## Dependencies
Depends on Tegra BPMP core APIs, BPMP ABI definitions, reset-controller core, and firmware transport via `tegra_bpmp_transfer()`.

## Integration Points
Called by the Tegra BPMP driver rather than binding as an independent platform driver. Reset IDs are BPMP firmware IDs.

## Risks
All behavior depends on firmware accepting command IDs and reset IDs. There is no status operation. Firmware error detail is collapsed to `-EINVAL`.

## Test/Build Signals
Build requires BPMP headers. Runtime signals are successful reset-controller registration and zero-return BPMP transfers for reset, assert, and deassert.
