# Research: sources/linux/sound/soc/amd/include/acp_2_2_sh_mask.h

## Purpose

This header provides bit masks and bit shifts for ACP 2.2 register fields. It complements `acp_2_2_d.h`: the `_D` header names register offsets, while this `_SH_MASK` header names the fields inside those registers. The file is generated-style hardware documentation and has no executable code.

## Important APIs/Data Structures

The exported API is a large set of `#define` constants following `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` naming. DMA fields cover channel reset/run/interrupt/circular/graceful-reset controls, descriptor start and count fields, priority, current descriptor and transfer counts, error status, descriptor base, maximum descriptor count, channel status, and grouping.

DSP and memory fields cover per-DSP cache/noncache offset and size registers, page enable, Onion/Garlic selection, debug PC, NMI, clock/reset, run-stall, wait, vector, and debug registers for DSP0 through DSP2. ACP-wide fields cover AXI-to-DAGB Onion/Garlic controls, error sources, performance counters, DAGB page/base groups, ACP control/status/soft reset, power management, BRB control, external interrupt masks and status/ack bits, software interrupt triggers, DSP interrupt control/status, timeout controls, semaphore and SRBM access, firmware status, timers, scratch registers, EFUSE disable bits, PGFSM controls, I2S pin and pad controls, voice wakeup, memory power state requests/status, and I2S speaker/mic/Bluetooth controller fields.

There are no structs or functions. The important data model is the mask/shift pair for each field.

## Control Flow

The header itself has only preprocessor declarations. Consumer control flow usually reads a register offset from `acp_2_2_d.h`, applies a mask and shift from this file, and then branches on status bits, programs control bits, or acknowledges interrupt bits.

## Dependencies

This file has no includes and depends only on the preprocessor. It assumes consumers use compatible integer widths for 32-bit hardware registers and the matching register offsets from `acp_2_2_d.h`.

## Integration Points

The field constants integrate with low-level ACP register access paths. DMA setup paths use the descriptor and channel masks. Interrupt handlers use `ACP_EXTERNAL_INTR_*`, `ACP_DSP*_INTR_*`, and `ACP_DSP_SW_INTR_*` masks. Power-management paths use `ACP_SOFT_RESET__*`, `ACP_PGFSM_*`, memory shutdown/deep-sleep/wakeup fields, and EFUSE disable bits. Audio DAI and DMA paths use the I2S field families for enable, FIFO, channel, interrupt, and DMA control.

## Risks

The highest risk is mask/shift mismatch against the register offset or hardware revision. Most definitions are plain constants, so bad composition can compile cleanly but corrupt unrelated register bits. Many status and ack fields share the same bit positions; consumers must know whether a write clears a bit or programs a mask. The generated file is highly repetitive, so hand-edited corrections can easily miss parallel definitions for other channels or DSP instances.

## Test/Build Signals

Compilation catches only missing symbols or syntax issues. Meaningful validation requires hardware tests that exercise DMA channel start/stop, interrupt masking and acknowledgment, DSP reset/run-state transitions, I2S data movement, and power-state transitions. There are no local tests or generated consistency checks in this header.
