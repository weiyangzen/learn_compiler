# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_qm_masks.h

## Purpose
This header provides the bitfield contract for the Gaudi2 `PDMA0_QM` queue-manager block. It does not define executable logic; instead it names the shifts and masks used by driver code to program queue-manager global control, producer/completion queues, command-processor state, arbitration, ARC-facing completion handling, error reporting, indirect APB access, and lightweight performance counters.

## Important APIs/data structures
- The public "API" is the macro set itself: `PDMA0_QM_<REGISTER>_<FIELD>_SHIFT` and `PDMA0_QM_<REGISTER>_<FIELD>_MASK`.
- Global block fields cover enable/stop/flush, AXI cache/protection overrides, error message enables, stop-on-error behavior, halt signaling, idle/stop status, and latched error causes.
- Queue-facing fields describe PQ/CQ/CP state such as queue enables, queue idle bits, CQ write-side consumer-index error bits, and fence overflow/underflow indications.
- CP-related fields expose command-processor configuration and watchdog control, including switch enable, watchdog enable, switch state, fence counters, and command execution error states.
- ARC and address-translation helpers expose fields for ARC completion queues, local-bus address bases, engine/QM base address windows, L2H compare/mask values, local range sizing, and secure push indicators.
- Indirect/debug fields cover `IND_GW_APB_*` access and performance counting fields such as `PERF_CNT_FREE_*`, `PERF_CNT_IDLE_*`, and `PERF_CNT_CFG`.

## Control flow
- There is no control flow in the file itself; it is a declarative bitfield table.
- The implied driver sequence is: compose a register value with `SHIFT`/`MASK` pairs, write the corresponding register from `pdma0_qm_regs.h`, then read status/error fields using the same macro family.
- Initialization-oriented fields come first conceptually: enable queues, set AXI/cache/protection overrides, configure error policy, then poll idle/stop status fields.
- Runtime error handling is implied by the `GLBL_ERR_STS*` and `GLBL_ERR_MSG_EN*` groups: software decodes faults, optionally masks reporting, and may stop or flush sub-units.
- Service/debug flows are implied by the indirect APB and performance-counter fields, which allow sideband access and observability without changing the basic queue topology.

## Dependencies
- This file depends on `pdma0_qm_regs.h` for register addresses; the masks are only useful when paired with the matching `mmPDMA0_QM_*` symbols.
- It also depends on standard Linux driver idioms for register field composition such as shift/mask packing and read-modify-write.
- Because the file is auto-generated, downstream code depends on naming consistency between this mask file and the matching hardware RTL/register database.

## Integration points
- Driver code that programs `PDMA0` queue-manager registers will use these macros when building control words for MMIO writes.
- Error and status integration is strong: `GLBL_ERR_STS*`, `GLBL_ERR_MSG_EN*`, and `SEI_*` fields are the decode layer for interrupt/error paths.
- Arbitration and queue integration is broad: the file covers PQ/CQ/CP control, ARC completion queues, PQC status, arbiter credits, local-range windows, and rate-limiter knobs, so it acts as the field-level vocabulary for almost the entire block.
- The file is implicitly paired with other AXUSER/register-bank headers in the same Gaudi2 `asic_reg` subtree when higher-level software coordinates PDMA data movement, MMU context, and security/AXI attributes.

## Risks
- The file is large and repetitive, so copy/paste or generator drift can create field-selection bugs that still compile cleanly.
- Many fields represent stop/flush/error policies; writing the wrong bits can stall queues or hide hardware faults rather than fail loudly.
- Reserved and sparse bit layouts appear throughout the error groups; software that writes full words without careful masking can corrupt unrelated control bits.
- Width assumptions are hardware-specific. Some fields are single-bit gates while adjacent fields are multi-bit queue masks; mixing them up would be easy in handwritten code.
- Because the file contains only constants, there is no runtime protection against combining an incorrect mask with the wrong register.

## Test/build signals
- Strong build signal: the header has a normal include guard and is pure preprocessor content, so it should compile anywhere these macros are included.
- Strong generation signal: the banner marks it as auto-generated and not intended for manual editing.
- Structural validation comes from pattern consistency: every meaningful field is represented by both `SHIFT` and `MASK`, and groups mirror the register families present in `pdma0_qm_regs.h`.
- There are no direct tests in the file. Practical validation would come from successful driver initialization, queue bring-up, interrupt/error decoding, and register readback matching the documented fields.
