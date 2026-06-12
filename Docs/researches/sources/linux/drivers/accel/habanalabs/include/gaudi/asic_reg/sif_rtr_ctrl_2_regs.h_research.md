# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_2_regs.h

## Purpose
This auto-generated header defines the MMIO register map for Gaudi `SIF_RTR_CTRL_2`, the third SIF router-control instance in this naming series. It exposes the same router programming surface as the other SIF RTR blocks, but with instance-2 addresses.

## Important APIs/Data Structures
The file is a pure macro header.

Important register families:
- `PERM_SEL` for route/permutation configuration.
- `HBM_POLY_H3_*` and `SRAM_POLY_H3_*` polynomial tables.
- `SCRAM_*` and `RL_*` registers controlling scrambling and reliability behavior for HBM, PCI, and SRAM.
- `E2E_*` registers for end-to-end enablement, size control, and global/per-channel counter wrap/count reporting.
- `NL_*` families for non-linear HBM/SRAM selection and offset programming.
- `RANGE_*_{AW,AR}_*` for secure and privileged address windows on write and read channels.
- `RGL_BANK_ID_*`, `RGL_WDT`, and `NL_HBM_PC_SEL_*` near the end of the map.

No functions, masks, or structs are provided.

## Control Flow
The header itself has no runtime flow. The implied hardware interaction is:
1. Populate static tables for polynomial and non-linear mapping state.
2. Program AW/AR privilege and security windows.
3. Turn on desired runtime features such as scrambling, reliability limits, and E2E accounting.
4. Observe counters and watchdog-related registers while traffic is active.

That ordering is inferred from naming.

## Dependencies
- MMIO access routines.
- External field encodings for each register.

The header has no textual include dependencies and no software abstractions of its own.

## Integration Points
Probable integration points:
- Instance-indexed SIF router initialization code.
- Reliability or diagnostics code that handles multiple SIF router instances uniformly.
- Fabric isolation code that must program instance-2 AW/AR range registers explicitly.

Those consumers are inferred from directory location and the repeated instance structure.

## Risks
- The file's repetition makes it easy to confuse instance 2 with instance 0, 1, or 3 during maintenance.
- The address windows and mapping tables are large enough that a single indexing bug could misconfigure a broad traffic class.
- No field masks are provided, so register packing errors would happen outside this header and be hard to trace back.

## Test/Build Signals
- Build signal: the header should compile cleanly wherever instance-2 constants are referenced.
- Static signal: structural parity with the other SIF RTR headers is a good sign that generation was consistent.
- Runtime signal: meaningful confidence requires hardware testing of range checks, mapping, and per-channel counters.
- No unit-test logic is present here.
