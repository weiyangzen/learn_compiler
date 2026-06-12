# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_0_regs.h

## Purpose
This auto-generated header defines the MMIO register map for Gaudi `SIF_RTR_CTRL_0`, a router-control block instance on the SIF fabric side. It gives software symbolic access to permutation, scrambling, reliability, non-linear mapping, access-range filtering, watchdog, and E2E instrumentation registers for instance 0.

## Important APIs/Data Structures
The file exports only `#define` address constants.

Primary register families:
- `PERM_SEL` for routing/permutation selection.
- `HBM_POLY_H3_*` and `SRAM_POLY_H3_*` polynomial tables.
- `SCRAM_*` and `RL_*` control/status registers for HBM, PCI, and SRAM reliability/scrambling paths.
- `E2E_*` enable, sizing, wrap, and count registers, including per-HBM-channel AW/AR counters near the tail.
- `NL_HBM_SEL_*`, `NON_LIN_EN`, `NL_SRAM_BANK_*`, `NL_SRAM_OFFSET_*`, `NL_HBM_OFFSET_*`, and `NL_HBM_PC_SEL_*` for non-linear address mapping.
- `RANGE_*_{AW,AR}_*` windows for secure and privileged write/read address filtering.
- `RGL_BANK_ID_*` and `RGL_WDT` for bank identification and watchdog-related control.

There are no field masks, helper functions, or C types in the file.

## Control Flow
There is no software control flow in the header itself. The implied hardware setup sequence is:
1. Select the routing/permutation mode.
2. Load polynomial and non-linear mapping tables.
3. Program secure/privileged AW and AR windows.
4. Enable scrambling, reliability, and E2E instrumentation.
5. Poll or sample counters/watchdog state during runtime diagnostics.

That sequencing is inferred from register names only.

## Dependencies
- Preprocessor expansion.
- MMIO helpers for the SIF RTR instance.
- External knowledge for bitfield composition, because no masks are present here.

The header is self-contained and does not include companion definitions.

## Integration Points
Likely integration points are:
- Gaudi SIF router initialization code for instance 0.
- Memory-path diagnostics that inspect E2E wrap/count registers.
- Security or isolation code that programs AW/AR privileged and secure ranges.
- Reliability or scrambling setup code for HBM/SRAM/PCI transactions.

These integration points are inferred from naming and directory context.

## Risks
- The file is large and highly repetitive, so caller loops can easily misaddress the wrong indexed register.
- This instance-specific map must not be mixed with other `SIF_RTR_CTRL_*` instances despite their identical structure.
- Missing field masks means callers have to rely on other sources for bit encodings.
- The presence of both setup registers and live counters increases the chance of accidental writes to diagnostic state.

## Test/Build Signals
- Build signal: compilation only proves the macro namespace exists.
- Static signal: the register families are internally regular and match the structure of a generated router-control map.
- Runtime signal: useful validation requires real MMIO interaction for mapping, range filtering, watchdog, and counter behavior.
- The header contains no direct unit-test surface.
