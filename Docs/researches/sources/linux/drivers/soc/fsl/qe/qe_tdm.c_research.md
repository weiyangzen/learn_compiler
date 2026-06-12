# Research: sources/linux/drivers/soc/fsl/qe/qe_tdm.c

## Purpose
This file implements QE TDM helper routines for UCC-based TDM users. It parses TDM-related device-tree properties, derives SI parameters, configures SIRAM entries for transmit and receive timeslots, and writes SI mode registers.

## Important APIs/Data Structures
Exported APIs are `ucc_of_parse_tdm()` and `ucc_tdm_init()`. The file works with `struct ucc_tdm`, `struct ucc_tdm_info`, `struct si_mode_info`, `struct si1`, and SIR/SIMR bit macros from `<soc/fsl/qe/qe_tdm.h>`. Helper `set_tdm_framer()` maps string values to E1/T1 constants.

## Control Flow
`ucc_of_parse_tdm()` reads receive and transmit sync clocks, timeslot masks, TDM ID, optional internal loopback, framer type, and SIRAM entry ID from the UCC node. It validates required properties and maps clock strings through `qe_clock_source()`. `ucc_tdm_init()` selects 24 or 32 timeslots based on T1/E1, fills TX and RX SIRAM tables with valid or idle entries according to masks, marks the last entries, builds the SI mode word, and writes the register for TDM port 0 through 3.

## Dependencies
The file depends on device-tree property APIs, QE clock parsing from `qe.c`, MMIO accessors, and QE TDM register definitions. It is built when `CONFIG_QE_TDM` is enabled, which defaults on for `FSL_UCC_HDLC`.

## Integration Points
UCC HDLC or other TDM-capable UCC drivers can call the parse helper during probe and `ucc_tdm_init()` after mapping SI/SIRAM resources. The resulting `ut_info->uf_info` fields feed UCC fast configuration.

## Risks
Required properties cause immediate `-EINVAL` when missing. Only `e1` and `t1` framer strings are accepted. TDM port values outside 0-3 only log an error after SIRAM has already been programmed. Timeslot mask width is treated as 32 bits, so callers must ensure masks match the selected framer's timeslot count.

## Test/Build Signals
Build requires `CONFIG_QE_TDM` and the QE TDM public header. Runtime validation should cover E1 and T1 masks, internal loopback mode, invalid clock/framer properties, and correct SI register selection for ports 0 through 3.
