# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_1_regs.h

## Purpose
This auto-generated header defines the MMIO register map for Gaudi `SIF_RTR_CTRL_1`. It serves the same router-control role as instance 0, but targets SIF router instance 1 with its own absolute register base addresses.

## Important APIs/Data Structures
The header contains only address macros and no executable code.

The visible register families are structurally identical to `SIF_RTR_CTRL_0`:
- `PERM_SEL`.
- `HBM_POLY_H3_*` and `SRAM_POLY_H3_*`.
- `SCRAM_*` and `RL_*` for HBM, PCI, and SRAM.
- `E2E_*` global and per-HBM-channel counter controls.
- `NL_*` selectors, bank tables, and offsets for non-linear routing.
- `RANGE_*_{AW,AR}_*` for secure and privileged access windows.
- `RGL_BANK_ID_*`, `RGL_WDT`, and `NL_HBM_PC_SEL_*`.

The semantic difference visible in this file is the `_1` instance prefix and the shifted absolute addresses.

## Control Flow
There is no C control flow in the header. The inferred usage flow is the same as other RTR control blocks:
1. Configure permutation and mapping tables.
2. Program security/privacy windows for AW and AR channels.
3. Enable data-path features such as scrambling, reliability, and E2E monitoring.
4. Read diagnostic counters and watchdog-related registers at runtime.

This flow is inferred from naming rather than proven behavior.

## Dependencies
- MMIO helpers capable of targeting this block's address range.
- External field definitions or hardware documentation for per-register bit meanings.

No includes, types, or helper macros are defined in the file.

## Integration Points
Likely integration points:
- SIF fabric bring-up code that iterates over router instances.
- Common helper routines parameterized by router index, using the `_1` constants when addressing instance 1.
- Diagnostics or isolation code that needs per-instance counters and address-window programming.

The shared structure with `SIF_RTR_CTRL_0/2/3` suggests instance-generic code is probable, though that is an inference from the map shape.

## Risks
- Because the structure matches neighboring instances almost exactly, copy/paste mistakes across instance headers are a practical risk.
- Large indexed tables make off-by-one and wrong-family bugs likely in caller code.
- The file gives no field-level protection or API wrapper, so all correctness rests on callers.

## Test/Build Signals
- Build signal: successful inclusion confirms the instance-1 register namespace is present.
- Static signal: the macro inventory matches the regular generated pattern seen in the other `SIF_RTR_CTRL_*` headers.
- Runtime signal: only hardware-level tests can confirm instance-1 routing, range filtering, and E2E counter behavior.
- There is no standalone unit-test target.
