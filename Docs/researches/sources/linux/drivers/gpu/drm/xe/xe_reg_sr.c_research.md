# Research: sources/linux/drivers/gpu/drm/xe/xe_reg_sr.c

## Purpose
Implements register save/restore bookkeeping, coalescing, MMIO application, dump, and readback/LRC validation for Xe register programming tables.

## Important APIs/Data Structures
- `xe_reg_sr_init()` initializes an xarray-backed register table and managed cleanup.
- `xe_reg_sr_add()` adds or merges a `xe_reg_sr_entry` when bit modifications are compatible.
- `xe_reg_sr_apply_mmio()` writes entries to hardware under forcewake.
- `xe_reg_sr_dump()`, `xe_reg_sr_readback_check()`, and `xe_reg_sr_lrc_check()` report and validate expected values.
- `struct xe_reg_sr_entry` and `struct xe_reg_sr` are defined in `xe_reg_sr_types.h`.

## Control Flow
Entries are stored by register address. Adds merge disjoint bit modifications for the same encoded register and reject conflicting clear/set masks. MMIO application computes masked-register writes or read-modify-write values, then writes either MCR multicast or regular MMIO. Readback helpers compare hardware or LRC default values against expected masks.

## Dependencies
Depends on xarray, DRM managed cleanup/printers, forcewake, GT MCR access, MMIO, LRC lookup, register definitions, and KUnit visibility hooks.

## Integration Points
RTP processing populates `xe_reg_sr`; whitelist code converts whitelist entries into engine register save/restore entries; GT and engine initialization paths apply and validate tables.

## Risks
Conflicting entries are discarded and counted only under KUnit builds. Masked register assumptions are noted as TODO validation. Non-LRC MMIO application asserts it is not used on SR-IOV VFs.

## Test/Build Signals
KUnit-visible exports and optional `errors` accounting provide test hooks. Runtime validation can use dump/readback/LRC check output after table processing and MMIO application.
