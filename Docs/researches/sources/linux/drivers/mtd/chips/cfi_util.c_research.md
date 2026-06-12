# Research: sources/linux/drivers/mtd/chips/cfi_util.c

## Purpose
This file provides command-set-independent CFI utilities. It centralizes geometry-aware command/address construction, query-mode management, extended query reads, fixup dispatch, and varsize erase-region iteration.

## Important APIs and Data Structures
- Delay helper: `cfi_udelay`.
- Command helpers: `cfi_build_cmd_addr`, `cfi_build_cmd`, `cfi_merge_status`, and `cfi_send_gen_cmd`.
- Query helpers: `cfi_qry_present`, `cfi_qry_mode_on`, `cfi_qry_mode_off`, and `cfi_read_pri`.
- Fixup helper: `cfi_fixup`.
- Region iterator: `cfi_varsize_frob`, which calls a `varsize_frob_t` callback per erase region block.

## Control Flow
Command construction starts by scaling offsets by device type and interleave, then adjusting unlock addresses for compatibility modes. `cfi_build_cmd` replicates a command byte/word across interleaved chips and large bank widths, respecting CFI endianness. `cfi_send_gen_cmd` combines address and command construction, optionally saving the previous map word, and writes to the map.

Query-mode entry tries several known command sequences: standard CFI, old Intel variants, ST M29DW, old SST, and SST 39VF640xB. Query presence checks for `Q`, `R`, `Y` at the standard offsets. Query exit sends reset/read-array commands and an extra reset for selected ST devices.

`cfi_read_pri` enters query mode, reads an extended vendor table into allocated memory, exits query mode, and restores XIP interrupt state if needed. `cfi_varsize_frob` validates range alignment against the active erase region, then walks block-sized chunks across regions and chips.

## Dependencies
The file depends on MTD CFI structures, map accessors, XIP support, CFI byte-order helpers, and kernel delay/allocation APIs. It exports symbols used by CFI probe and command-set drivers, including FWH lock helpers.

## Integration Points
`cfi_probe.c`, `jedec_probe.c`, and CFI command-set implementations use these helpers to avoid duplicating bus-width and interleave logic. `fwh_lock.h` uses `cfi_varsize_frob` to map lock/unlock operations across variable erase regions.

## Risks
Geometry calculations are subtle: a wrong interleave, bank width, or device type produces command writes at the wrong physical offsets. Query-mode entry intentionally tries vendor-specific sequences, which can perturb devices if the wrong sequence is accepted. `cfi_varsize_frob` assumes region tables are ordered and that the requested offset falls inside a region; bad geometry can lead to bad indexing.

## Test and Build Signals
Build success is required for CFI-based chip drivers. Runtime signals include successful CFI and JEDEC probing across x8/x16/x32 and interleaved maps, correct command-set dispatch, correct extended-query output, and varsize lock/erase operations across mixed-size regions.
