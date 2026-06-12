# Research: sources/linux/drivers/scsi/sym53c8xx_2/sym_fw1.h

## Purpose
`sym_fw1.h` contains the generic NCR/Symbios SCRIPTS firmware template used by the 53C8XX driver for chips that do not use the load/store-based firmware. It defines the script A/B/Z layout structures and initializes large static arrays of SCRIPTS instructions for selection, reselection, message handling, data transfer, completion, error paths, and the snoop-test program.

## Important APIs/Data Structures
The key structures are `struct SYM_FWA_SCR`, `struct SYM_FWB_SCR`, and `struct SYM_FWZ_SCR`. Script A contains high-frequency/on-chip fragments such as `start`, `getjob_begin`, `select`, `dispatch`, `data_in`, `data_out`, `done`, `idle`, `reselect`, and phase-mismatch helpers. Script B contains main-memory support paths for no-data, abort selection, message negotiation (`wdtr`, `sdtr`, `ppr`), bad messages, data overrun, reselection errors, and data variables. Script Z contains `snooptest` and `snoopend`.

The initialized arrays use SCRIPTS macros from `sym_defs.h` and relocation macros from `sym_fw.h`, including `PADDR_A`, `PADDR_B`, `HADDR_1`, `RADDR_1`, `SCR_COPY`, `SCR_CHMOV_TBL`, `SCR_JUMP`, `SCR_INT`, and `SCR_DATA_ZERO`.

## Control Flow
The firmware starts by enabling LED activity, clearing SIGP, checking for host-requested script stop, copying queue positions, and fetching the next job. It selects a target, sends identify/command messages, dispatches by SCSI phase, performs table-driven data moves through generated `data_in`/`data_out` areas, handles status/message-in completion, records done-queue progress, and returns to idle. Reselection paths decode LUN/tag information and recover the CCB/DSA. Script B handles slower exception and negotiation flows, while Script Z performs a small memory snoop coherency test.

## Dependencies
This header is intended to be included by `sym_fw.c` with `SYM_FWA_SCR`, `SYM_FWB_SCR`, and `SYM_FWZ_SCR` macro-renamed to concrete firmware symbol names. It depends on SCSI message/status constants, `SYM_CONF_MAX_SG`, `SYM_CONF_MAX_TASK`, optional target-role/IARB feature macros, and structures such as `struct sym_hcb`, `struct sym_ccb`, and `struct sym_dsb` for offsets.

## Integration Points
`sym_fw.c` builds offset tables from the structures in this file, creates the `NCR-generic` firmware descriptor, fills the generated data-move areas, patches LED/IARB/queue addresses, and relocates the script before execution. The host-interface code later starts the SCRIPTS processor at labels exposed through `sym_fw.h`.

## Risks
The comment warning is central: structure field lengths must match the initialized script fragments, or all later offsets become wrong. Conditional compilation changes fragment lengths, so label compatibility must be maintained across feature configurations. The firmware embeds self-modifying script areas and relocation placeholders; changing instruction counts or placeholder ordering can break runtime patching. Because this file is instruction data rather than normal C flow, compile success does not prove script correctness.

## Test/Build Signals
Build signals include successful inclusion from `sym_fw.c`, valid `offsetof` generation for all labels, and no initializer-size mismatches. Runtime signals include successful firmware #1 selection on generic-compatible chips, successful script binding, passing snoop test, target selection/reselection, negotiation, data transfer, residual/phase-mismatch handling, and clean completion/error interrupts.
