# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/sif_rtr_ctrl_5_regs.h

## Purpose
This header defines the auto-generated register-address namespace for the Gaudi `SIF_RTR_CTRL_5` block, another `RTR_CTRL` hardware instance. Its purpose is to let driver code target the fifth router-control slice when configuring permissions, scrambling/hash polynomials, per-target rate limiting, E2E measurement state, and non-linear SRAM/HBM mapping tables.

## Important APIs/data structures
The file contains only `#define` constants for MMIO offsets.

Important macro families:
- `mmSIF_RTR_CTRL_5_PERM_SEL`: top-level selection/permission control for the instance.
- `mmSIF_RTR_CTRL_5_HBM_POLY_H3_0..27`: HBM polynomial table entries.
- `mmSIF_RTR_CTRL_5_SRAM_POLY_H3_0..14`: SRAM polynomial table entries.
- `mmSIF_RTR_CTRL_5_SCRAM_SRAM_EN`, `mmSIF_RTR_CTRL_5_SCRAM_HBM_EN`: enable controls for scramble logic.
- `mmSIF_RTR_CTRL_5_RL_HBM_*`, `mmSIF_RTR_CTRL_5_RL_PCI_*`, `mmSIF_RTR_CTRL_5_RL_SRAM_*`: path-specific rate-limit controls for enable, saturation, reset, timeout, and reduction behavior.
- `mmSIF_RTR_CTRL_5_E2E_*`: E2E read/write size programming and AW/AR counter set, wrap, and count state for PCI/HBM flows.
- `mmSIF_RTR_CTRL_5_NL_*`: non-linear HBM selector, SRAM bank assignment, and offset registers.

These macros are consumed through external register-access APIs rather than directly exposing callable interfaces.

## Control flow
The header has no direct control flow. The register naming implies a programming flow similar to:
1. Establish access context through `PERM_SEL`.
2. Load HBM/SRAM polynomial tables.
3. Enable scrambling only after table programming is complete.
4. Configure per-path rate-limit state and clear/reset counters where needed.
5. Program E2E generators or counters, then sample `*_CNT` registers.
6. Define non-linear bank/offset mappings and enable them via `NON_LIN_EN`.

The sequence is inferred from register semantics; exact ordering must be implemented by the driver.

## Dependencies
- Pure C-preprocessor dependency for symbol expansion.
- Hardware dependency on the `SIF_RTR_CTRL_5` MMIO region existing at the encoded addresses.
- Software dependency on surrounding HabanaLabs/Gaudi code that supplies field masks, accessors, locking, and lifecycle control.

## Integration points
- Used by Gaudi driver code that needs the fifth router-control block specifically.
- Fits into larger initialization and tuning flows alongside sibling `sif_rtr_ctrl_*_regs.h` headers.
- Supports integration with memory-routing, QoS/rate-limiting, validation, and diagnostic code paths that operate on specific SIF instances.

## Risks
- The register set is nearly identical to adjacent instances, so accidental cross-instance usage is an obvious maintenance hazard.
- No bitfield metadata appears here; consumers can still compile while programming invalid values.
- Scrambling and non-linear remap state can affect address interpretation globally for the targeted path, increasing blast radius of bad writes.
- E2E and rate-limit reset/counter registers may have destructive side effects if touched during live traffic.
- Because the file is generated, any manual fix applied here would likely be lost in regeneration rather than corrected at the source generator.

## Test/build signals
- Build signal: inclusion in C sources should be trivial because the file is macro-only.
- Static signal: address progression is internally consistent with a dedicated `0x356...` instance range, which supports the interpretation that this is a distinct hardware slice.
- Runtime signal: validation requires hardware-facing tests that confirm writes land in the correct instance and that scrambling, throttling, and E2E counter features behave independently from neighboring router-control blocks.
