# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_2_regs.h

## Purpose
This file defines the auto-generated MMIO register map for `NIF_RTR_CTRL_2`, the third enumerated instance of Gaudi's `RTR_CTRL` block. Its purpose is to expose named register constants for instance 2 so low-level driver code can configure and inspect this router-control block without hard-coded numeric literals.

## Important APIs and Data Structures
No functions, types, or composite data structures are declared here. The header's substantive interface is a fixed macro table under the `mmNIF_RTR_CTRL_2_*` namespace. Key groups are:

- One top-level selector register: `PERM_SEL`.
- 28 HBM polynomial registers and 15 SRAM polynomial registers under `HBM_POLY_H3_*` and `SRAM_POLY_H3_*`.
- Scrambler and rate-limiter controls via `SCRAM_*` and `RL_*` registers, including enable, saturation, reset, timeout, and reduction controls.
- End-to-end path programming and telemetry via `E2E_HBM_EN`, `E2E_PCI_EN`, transfer-size registers, programmable counter seeds/wraps, and per-HBM-channel AR/AW wrap and count registers.
- Non-linear mapping support through `NON_LIN_EN`, `NL_HBM_SEL_*`, `NL_SRAM_BANK_*`, `NL_SRAM_OFFSET_*`, `NL_HBM_OFFSET_*`, and `NL_HBM_PC_SEL_*`.
- Four 16-entry range-table matrices for secure and privileged AW/AR base/mask configuration plus four hit-status registers.
- RGL governance registers for configuration, shift, expected latency, token buckets, bank IDs, and watchdog observation.

This instance occupies addresses `0x3A6108` through `0x3A6CBC`.

## Control Flow
The file itself has no runtime behavior. The control-flow implications for consumers are straightforward:

1. Include this header when controlling `NIF_RTR_CTRL_2`.
2. Write static configuration tables before enabling traffic-sensitive features.
3. Toggle feature enables and reset registers as part of initialization or recovery.
4. Program timeouts, wraps, tokens, and expected-latency parameters.
5. Poll or snapshot telemetry/status registers to verify routing, enforcement, and throttling outcomes.

This inferred flow is based on register naming only. The header does not encode ordering guarantees, error handling, or bit layout.

## Dependencies
- Standard preprocessor support.
- Include guard `ASIC_REG_NIF_RTR_CTRL_2_REGS_H_`.
- Auto-generated register-description pipeline.

There are no direct source-level dependencies on other project files in the header body. Operationally, outside code must provide MMIO read/write helpers and semantic knowledge of the register fields.

## Integration Points
- Gaudi initialization code can bind instance 2 setup logic to this namespace.
- Common code that handles scrambling, non-linear address translation, or protection windows can target this block by switching only the symbol prefix.
- Debug, perf, or validation tooling can read `E2E_*_CTR_CNT`, `RANGE_*_HIT_*`, and `RGL_WDT` registers as observable outputs from the block.
- Driver flows that partition work across multiple router-control instances can assign instance 2 to the `0x3A6xxx` aperture represented here.

## Risks
- The file is declarative only; misuse is easy if field semantics are not sourced elsewhere.
- Repeated indexed tables create room for subtle addressing mistakes, especially in loops that mix AW/AR, SEC/PRIV, or HBM/SRAM families.
- A wrong-instance include would still compile and likely misprogram neighboring hardware.
- Auto-generated status means any hand-maintained local corrections are fragile.
- Registers related to security windows and rate governance can affect correctness, isolation, and performance simultaneously.

## Test and Build Signals
- Build signal: the header is low-risk to compile because it defines macros only.
- Build signal: the macro prefix isolates instance 2 names from the adjacent router-control blocks.
- Test signal: correct integration can be probed through the block's own observability registers, especially hit flags, saturations, watchdog, and E2E counters.
- Test signal: confirming that accesses land in `0x3A6108` to `0x3A6CBC` helps distinguish instance-2 programming from the surrounding controller windows.
