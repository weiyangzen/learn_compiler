# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/nif_rtr_ctrl_3_regs.h

## Purpose
This header provides the auto-generated register-address definitions for the `NIF_RTR_CTRL_3` instance of the Gaudi `RTR_CTRL` hardware block. It exists so code interacting with router-control block 3 can refer to named registers rather than embedding absolute MMIO constants. Functionally, it mirrors the sibling `nif_rtr_ctrl_*` headers and shifts the map into the instance-3 address range.

## Important APIs and Data Structures
The file contains no executable API and no typed data structures. The meaningful interface is the macro set prefixed with `mmNIF_RTR_CTRL_3_`. Important families include:

- `PERM_SEL` for instance policy selection.
- `HBM_POLY_H3_*` and `SRAM_POLY_H3_*` for scrambling/hash polynomial tables.
- `SCRAM_HBM_EN`, `SCRAM_SRAM_EN`, and `RL_*` groups for enabling and tuning scrambling and path-specific rate limiting.
- `E2E_*` groups for end-to-end validation or accounting, including global read/write size control, PCI/HBM counter setup, and detailed HBM channel AR/AW wrap/count registers.
- `NON_LIN_EN` plus `NL_*` tables for non-linear address/bank translation behavior.
- `RANGE_SEC_*` and `RANGE_PRIV_*` AW/AR tables with 16 entries per low/high base/mask set and associated hit registers.
- `RGL_*` configuration, latency, token, bank-ID, and watchdog registers.

The defined addresses span `0x3B6108` to `0x3B6CBC`.

## Control Flow
The header has no internal control flow. From a consumer perspective, it supports a typical MMIO programming sequence:

1. Select this header when acting on controller 3.
2. Populate static tables for scrambling, remapping, and protection windows.
3. Enable or reset individual traffic-management and validation features.
4. Adjust thresholds, timeouts, token values, and counter behavior as part of tuning.
5. Read status/counter registers to verify enforcement and traffic behavior.

The file does not state mandatory ordering or dependencies among these steps.

## Dependencies
- Include guard `ASIC_REG_NIF_RTR_CTRL_3_REGS_H_`.
- Pure macro-based definitions.
- External generation source for the register list.

There are no local includes or referenced helper macros in the body. Real use depends on driver code outside this file to perform register access and define field-level values.

## Integration Points
- Low-level Gaudi driver code can use this file as the canonical symbol map for `NIF_RTR_CTRL_3`.
- Any per-instance abstractions around router-control setup can map instance 3 to this header without changing higher-level logic.
- Security or privilege routing setup can write the AW/AR range tables through the `RANGE_*` groups here.
- Runtime instrumentation can monitor `E2E_*`, `RL_*_SAT`, `RANGE_*_HIT_*`, and `RGL_WDT` registers to diagnose controller-3 behavior.

## Risks
- The register map is extensive and repetitive; incorrect index arithmetic is a realistic consumer bug source.
- Register semantics are only implied by names, so developers lacking separate bitfield definitions may guess incorrectly.
- Copying code across controller instances can silently preserve the wrong prefix and steer accesses to the wrong address block.
- Since the file is generated, fixes belong in the generator/source database, not here.
- Misuse of the secure/privileged range tables can produce access-control faults or missing enforcement.

## Test and Build Signals
- Build signal: macro-only content means the header should integrate cleanly into builds.
- Build signal: namespacing is explicit and prevents collisions with `_0`, `_1`, `_2`, `_4`, `_5`, and `_6` symbols.
- Test signal: the hardware map offers built-in observability through counters, saturation flags, hit registers, and watchdog state.
- Test signal: validating MMIO accesses against the `0x3B6108` to `0x3B6CBC` window helps ensure the correct controller instance is targeted.
