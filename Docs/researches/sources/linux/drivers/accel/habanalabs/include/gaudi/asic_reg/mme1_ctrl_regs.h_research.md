# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/mme1_ctrl_regs.h

## Purpose
This auto-generated header defines the `MME1_CTRL` register block for a second Gaudi MME engine. It is the same control/descriptor schema as `mme0_ctrl_regs.h`, but mapped into a different MMIO base range, allowing software to program a separate replicated MME instance.

## Important APIs/data structures
Like `mme0_ctrl_regs.h`, the interface is a macro register map rather than functions or structs. Major groups are:

- Primary descriptor programming under `mmMME1_CTRL_ARCH_*`
- Control/status/interrupt/reset registers such as:
  - `mmMME1_CTRL_CMD`
  - `mmMME1_CTRL_STATUS1`
  - `mmMME1_CTRL_RESET`
  - `mmMME1_CTRL_INTR_CAUSE`
  - `mmMME1_CTRL_INTR_MASK`
- Synchronization and pacing controls:
  - `mmMME1_CTRL_SYNC_OBJECT_FIFO_TH`
  - `mmMME1_CTRL_PCU_RL_*`
  - `mmMME1_CTRL_EZSYNC_OUT_CREDIT`
- Debug and power/performance knobs:
  - `mmMME1_CTRL_CS_DBG_*`
  - `mmMME1_CTRL_EU_POWER_SAVE_DISABLE`
  - `mmMME1_CTRL_TE_CLOSE_CGATE`
  - BF16/FP32 dummy registers
- Four shadow descriptor banks:
  - `mmMME1_CTRL_SHADOW_0_*`
  - `mmMME1_CTRL_SHADOW_1_*`
  - `mmMME1_CTRL_SHADOW_2_*`
  - `mmMME1_CTRL_SHADOW_3_*`

The key structural fact is that the entire descriptor model, including tensor banks `S`, `L`, and `O`, AGU local/remote offsets, descriptor metadata, and shadow replicas, is duplicated for MME1.

## Control flow
The programming flow is the same as for MME0:

1. Populate the live `ARCH_*` descriptor image with tensor layout, base addresses, loop/ROI fields, AGU offsets, and descriptor metadata.
2. Trigger execution or state transitions through `mmMME1_CTRL_CMD`.
3. Observe `STATUS1`, interrupts, and stall/debug counters to determine progress or failure.
4. Use PCU rate-limiter and sync-object settings to shape interaction with the broader execution pipeline.
5. Stage additional work in `SHADOW_0` through `SHADOW_3` to support pipelined or preloaded descriptors.

The diff against `mme0_ctrl_regs.h` shows the control flow contract is unchanged; only the block identity and address base differ.

## Dependencies
This header depends semantically on the same external components as `mme0_ctrl_regs.h`:

- MME descriptor-building logic in the driver.
- Queue-manager or scheduler logic that selects the target MME instance.
- Synchronization and interrupt infrastructure that consumes the sync-object and interrupt fields.
- The generated ASIC register database that produced the file.

It also depends conceptually on multi-engine scheduling policy: software must decide when work should target MME1 instead of MME0.

## Integration points
Likely integration points are:

- Multi-engine submission code that selects the MME1 register base for a given job or hardware queue.
- Shared descriptor-emission helpers parameterized by engine index.
- Debug and telemetry paths comparing state across MME0 and MME1.
- Bring-up code validating that replicated MME instances behave consistently despite separate address windows.

This file is especially useful in combination with:

- `mme0_ctrl_regs.h` for cross-instance comparison.
- `gaudi_regs.h`, which aggregates both headers into one include.

## Risks
- Because the file is nearly identical to `mme0_ctrl_regs.h`, there is a high risk of copy-paste mistakes in consuming code that writes MME0 addresses when it intended MME1, or vice versa.
- Shared helper code may accidentally hardcode one engine's base assumptions if it is not properly parameterized.
- Debugging cross-engine issues can be confusing because symbol names differ only by `0` vs `1` and the base address range shifts from `0x60000...` to `0xE0000...`.
- Any hardware or firmware asymmetry that exists despite the nominally replicated map would be invisible here, because the header documents only offsets, not behavioral differences.

## Test/build signals
- A direct diff versus `mme0_ctrl_regs.h` shows a structural clone with only prefix/base-address substitutions. That is a strong signal of replicated hardware design.
- The header is auto-generated and include-guarded, with the same section ordering and shadow-bank layout as MME0.
- There are no inline comments documenting semantic differences from MME0, which implies downstream tests should verify both engines independently rather than assuming perfect equivalence.
