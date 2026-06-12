# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_5_regs.h

## Purpose
This header is the generated register map for Gaudi router-control instance `NIF_RTR_CTRL_5`. Its purpose is to publish the absolute register addresses for the fifth `RTR_CTRL` instance so low-level driver code can configure and inspect that hardware block through named constants.

## Important APIs and Data Structures
The interface is entirely macro-based and uses the `mmNIF_RTR_CTRL_5_*` naming convention. There are no functions or typed layouts. The key register groups are:

- `PERM_SEL`.
- `HBM_POLY_H3_*` and `SRAM_POLY_H3_*` tables.
- `SCRAM_HBM_EN`, `SCRAM_SRAM_EN`, and `RL_*` families for rate limiting and scrambling.
- `E2E_*` configuration and observability registers, including global controls and detailed per-channel AR/AW counter wrap/count registers for HBM0-HBM3, channels 0 and 1.
- `NON_LIN_EN` and `NL_*` registers for non-linear HBM/SRAM routing tables.
- `RANGE_SEC_*` and `RANGE_PRIV_*` AW/AR matrices for secure and privileged region filtering.
- `RGL_*` registers for latency expectation, token, bank identity, shift, config, and watchdog management.

The controller-5 address map runs from `0x3D6108` to `0x3D6CBC`.

## Control Flow
This file contains no procedural logic, but its intended place in execution is as follows:

1. During setup for router-control block 5, include or reference this register namespace.
2. Program lookup-table style registers first, such as polynomials, non-linear offsets, and security/privilege windows.
3. Enable scramblers, rate limiters, and E2E features as needed.
4. Adjust watchdog, timeout, latency, and token behavior during tuning or recovery.
5. Read counters, hit registers, and saturation outputs for confirmation and debugging.

The header does not specify synchronization rules, ordering constraints, or field encodings.

## Dependencies
- Include guard `ASIC_REG_NIF_RTR_CTRL_5_REGS_H_`.
- C preprocessor macro support.
- The generator that emits auto-derived register definitions.

No other project symbols are referenced. Downstream code must provide the actual MMIO access layer and field semantics.

## Integration Points
- Gaudi driver code addressing `NIF_RTR_CTRL_5` can use this header as its register constant source.
- Generic helper routines for configuring the `RTR_CTRL` family can swap to the `_5` prefix to act on this instance.
- Protection programming can populate the 16-entry AW/AR secure and privileged tables here.
- Validation code can observe traffic and policy effects through E2E counters, range-hit registers, saturation indicators, and watchdog state.

## Risks
- Similarity across the seven `nif_rtr_ctrl_*` headers makes wrong-instance usage easy and dangerous.
- The file is address-only; field-level misuse remains possible without additional documentation.
- Indexed range tables and channel counters invite fencepost and loop-bound errors.
- Security/privacy and traffic-shaping controls can create failures that are subtle rather than immediately fatal.
- Generated files are not durable places for manual fixes.

## Test and Build Signals
- Build signal: the header should preprocess cleanly in isolation because it defines no code or types.
- Build signal: distinct `_5` namespacing cleanly separates this instance from the others.
- Test signal: integration validation can key on activity in the `0x3D6108` to `0x3D6CBC` register window.
- Test signal: the file exposes multiple hardware feedback points suitable for bring-up, including `E2E_*_CTR_CNT`, `RANGE_*_HIT_*`, `RL_*_SAT`, and `RGL_WDT`.
