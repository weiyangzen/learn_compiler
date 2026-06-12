# Research: sources/linux/drivers/net/ipa/reg/gsi_reg-v3.5.1.c

## Purpose

This file defines the GSI register descriptors for IPA v3.5.1/GSI v1.3 hardware. It is mostly the v3.x register layout plus the `HW_PARAM_2` capability register.

## Important APIs/Data Structures

- Exports `const struct regs gsi_regs_v3_5_1`.
- `reg_array[]` maps GSI register IDs to static `struct reg` descriptors.
- Channel descriptors include context, QoS, scratch, and doorbell registers.
- Event descriptors include event context, event scratch, and event doorbell registers.
- `HW_PARAM_2` exposes IRAM size, channel/event counts per EE, pending translate, and channel full-logic fields.
- Interrupt and diagnostics descriptors include `CNTXT_*`, `ERROR_LOG`, `ERROR_LOG_CLR`, and `CNTXT_SCRATCH_0`.

## Control Flow

- The file contributes static data only.
- GSI code selects this table for v3.5.1 platforms and performs all register access through generic helpers from `reg.h`.
- Field masks are used by command, context, interrupt, and error handling paths to encode or decode register values.

## Dependencies

- Depends on GSI ID definitions from `gsi_reg.h`.
- Depends on `GSI_EE_AP` from `ipa_version.h` for per-EE offset formulas.
- Depends on `REG*` macros and `struct regs` from `reg.h`.
- Uses Linux bit-mask macros.

## Integration Points

- Integrates with GSI hardware discovery through `HW_PARAM_2`.
- Channel and event-ring setup use the context and doorbell descriptors.
- Interrupt paths use the context source, global, GSI, and IEOB interrupt descriptors.
- Error handling reads `ERROR_LOG` and clears it through `ERROR_LOG_CLR`.

## Risks

- The v3.5.1 table is close to v3.1; small deltas like `HW_PARAM_2` are easy to miss during maintenance.
- Wrong field widths in `HW_PARAM_2` can misreport channel/event capacity.
- Descriptor array holes or wrong indices can produce null register descriptors at runtime.

## Test/Build Signals

- Build signal is the exported `gsi_regs_v3_5_1` resolving for version selection code.
- Runtime signal is correct GSI capability discovery and successful ring/channel initialization on v3.5.1 hardware.
- `WARN()` messages from generic register helpers are strong evidence of ID or field mismatch.
