# Research: sources/linux/drivers/soc/fsl/qe/ucc.c

## Purpose
This file implements common QUICC Engine UCC mux and clock routing helpers. It configures UCC management muxing, slow versus fast UCC type, grant/TSA/breakpoint bits, NMSI RX/TX clock sources, and TDM clock/sync routing.

## Important APIs and Data Structures
Public helpers include `ucc_set_qe_mux_mii_mng`, `ucc_set_type`, `ucc_mux_set_grant_tsa_bkpt`, `ucc_set_qe_mux_rxtx`, `ucc_set_tdm_rxtx_clk`, and `ucc_set_tdm_rxtx_sync`. Internal helpers map UCC numbers to CMXUCR registers and translate `enum qe_clock` plus TDM number into hardware bit values and shifts. The code operates on global `qe_immr->qmx` registers.

## Control Flow
Callers validate a UCC number and direction, then the helper maps the target to a mux register and writes a masked field. NMSI clock configuration uses CMXUCR tables per register group. TDM clock and sync configuration selects common, RX-only, or TX-only sources based on TDM index and direction, then updates `cmxsi1cr_l`, `cmxsi1cr_h`, or `cmxsi1syr`.

## Dependencies
The file depends on QE I/O helpers, global QE IMMR mapping, `cmxgcr_lock`, and enums from QE/UCC headers. It assumes the QUICC Engine common code has initialized `qe_immr`.

## Integration Points
UCC fast and slow initializers use these helpers when configuring TSA versus NMSI mode and clocks. The TSA driver uses `ucc_set_qe_mux_tsa` through macro wrappers in headers. Ethernet, UART, QMC, and TDM-capable clients rely on the routing decisions made here.

## Risks
The clock compatibility tables are hardware-specific and return `-EINVAL` or `-ENOENT` for unsupported combinations. Incorrect UCC numbering or direction silently targets the wrong mux field if validation misses a case. Some functions are exported in headers via wrappers, so ABI users depend on stable semantics.

## Test and Build Signals
Build signals are successful compilation of QE clients and no missing symbols. Runtime tests should cover every valid UCC number, invalid clock combinations, TSA and non-TSA modes, and TDM indices 0 through 7 with both RX and TX directions.
