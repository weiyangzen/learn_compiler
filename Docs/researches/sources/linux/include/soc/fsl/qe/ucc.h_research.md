# Research: sources/linux/include/soc/fsl/qe/ucc.h

## Purpose
Declares common QUICC Engine Universal Communication Controller (UCC) helpers for selecting fast/slow mode and configuring QE mux routing for clocks, MII management, TDM sync/clock, grant, TSA, and breakpoint signals.

## Important APIs/Data Structures
Defines `UCC_MAX_NUM`, `enum ucc_speed_type`, and functions `ucc_set_type()`, `ucc_set_qe_mux_mii_mng()`, `ucc_set_qe_mux_rxtx()`, `ucc_set_tdm_rxtx_clk()`, `ucc_set_tdm_rxtx_sync()`, and `ucc_mux_set_grant_tsa_bkpt()`. Inline wrappers set or clear grant, TSA, and breakpoint bits using QE CMXUCR masks.

## Control Flow
UCC setup code chooses fast or slow mode for a UCC number, routes Rx/Tx clocks and TDM sync sources through QE mux registers, optionally enables MII management, and toggles grant/TSA/breakpoint support before protocol-specific initialization.

## Dependencies
Includes QE memory map and common QE definitions. It depends on QE clock enums, communication direction enums, and mux register masks from `qe.h`.

## Integration Points
Included by UCC fast, UCC slow, and TDM headers and drivers. It centralizes cross-cutting mux setup before UCC-specific protocol code runs.

## Risks
UCC numbers are limited to 0-7; invalid numbering can route the wrong hardware block. Clock and direction mismatches lead to silent link failures. Grant/TSA/breakpoint bits share a helper and mask, so callers must pass the correct mask through wrappers.

## Test/Build Signals
Build signals include UCC fast/slow users compiling. Runtime signals include UCC mode selection, correct mux clock routing, functioning MII management paths, and protocol links becoming active after mux setup.
