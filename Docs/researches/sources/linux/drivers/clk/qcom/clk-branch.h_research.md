# Research: sources/linux/drivers/clk/qcom/clk-branch.h

## Purpose
- Declares the hardware description structures and inline helper bits for Qualcomm branch clocks.
- Standardizes how controller drivers describe CBCR-style clock gates, their halt semantics, and optional memory-gating extensions.

## Important APIs/Data Structures
- `struct clk_branch` stores HWCG, halt-register, halt-bit, halt-policy, and embedded `clk_regmap` state.
- `struct clk_mem_branch` extends `clk_branch` with memory enable, memory ack, inversion, and mask fields.
- Halt policy constants such as `BRANCH_HALT`, `BRANCH_HALT_ENABLE`, `BRANCH_HALT_DELAY`, and `BRANCH_HALT_SKIP` define how the `.c` implementation validates state transitions.
- Inline helpers like `qcom_branch_set_force_mem_core()`, `qcom_branch_set_force_periph_on()`, `qcom_branch_set_wakeup()`, and `qcom_branch_set_clk_en()` provide direct CBCR field manipulation.

## Control Flow
- Drivers populate one of these structs statically, select an exported ops table, and register the embedded `clk_regmap`.
- The inline helpers are typically used during probe or power-management setup to preconfigure CBCR behavior around sleep, wakeup, or memory-retention policies.
- Runtime enable/disable semantics are delegated to `clk-branch.c`, which interprets the fields declared here.

## Dependencies
- Requires `<linux/bitfield.h>` and `<linux/clk-provider.h>`.
- Depends on `clk-regmap.h` because branch clocks reuse the regmap-backed clock base struct.
- Assumes regmap accessors are available to the caller for the inline CBCR helper functions.

## Integration Points
- Used widely by Qualcomm GCC, MMCC, APCS, and similar clock controller drivers to describe leaf gates.
- The CBCR constants align this header with the status interpretation code in `clk-branch.c`.
- The `to_clk_branch()` and `to_clk_mem_branch()` macros are the standard cast path for branch-specific ops.

## Risks
- These structs are thin hardware descriptors, so incorrectly populated offsets, bit numbers, or invert flags will compile cleanly but misdrive hardware.
- The inline helper functions directly write to shared CBCR registers; callers need to understand any concurrent users or boot firmware assumptions.

## Test/Build Signals
- Build-time signal is simple: drivers using static initializers must match field names and available exported ops declarations.
- Runtime validation comes indirectly from successful branch enable/disable and expected memory-ack behavior in consumers.
