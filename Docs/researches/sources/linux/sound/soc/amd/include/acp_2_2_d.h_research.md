# Research: sources/linux/sound/soc/amd/include/acp_2_2_d.h

## Purpose

This header is generated-style ACP 2.2 register documentation. It maps symbolic `mmACP_*` register names to ACP register offsets, starting with DMA channel registers at `0x5000` and ending with I2S Bluetooth component registers at `0x5289`. The file contains no executable logic; its role is to give ACP drivers stable constants for MMIO register addressing.

## Important APIs/Data Structures

The exported interface is a flat list of preprocessor macros. Major register families include `mmACP_DMA_CNTL_0` through `mmACP_DMA_CNTL_15`, descriptor start/count/current/transfer/error status registers, descriptor base and channel status/group registers, three DSP register groups `mmACP_DSP0_*`, `mmACP_DSP1_*`, and `mmACP_DSP2_*`, AXI-to-DAGB Onion/Garlic control and performance registers, ACP control/status/reset/power/interrupt registers, software interrupt and DSP interrupt registers, semaphore and SRBM indirect access registers, firmware/timer/scratch registers, voice wakeup registers, memory power state registers, and I2S controller blocks for speaker, mic/speaker, and Bluetooth paths.

There are no C structs or functions. The naming convention is the important API: `mm`-prefixed register offsets pair with field masks and shifts from `acp_2_2_sh_mask.h`.

## Control Flow

The file has only include guards and macro declarations. Runtime control flow comes from code that includes it, typically by adding these offsets to an ACP MMIO base and using the companion bitfield definitions to read, write, mask, or poll the registers.

## Dependencies

This file depends only on the C preprocessor. It does not include other headers and does not require kernel types. Its consumers are expected to know the ACP MMIO base, register access helpers, and field semantics supplied by `acp_2_2_sh_mask.h`.

## Integration Points

The register map integrates with AMD ACP audio support code that drives DMA, DSP, interrupt, power, and I2S hardware. The DMA channel block is a likely integration point for PCM buffer setup and interrupt-on-completion handling. The `mmACP_EXTERNAL_INTR_*`, `mmACP_DSP*_INTR_*`, and `mmACP_ERROR_SOURCE_STS` registers connect interrupt handlers and error reporting. The I2S `mmACP_I2SSP_*`, `mmACP_I2SMICSP_*`, and `mmACP_I2SBT_*` blocks connect ALSA SoC DAI and DMA programming paths.

## Risks

The macros encode hardware ABI values, so any incorrect offset can silently redirect MMIO accesses to the wrong register. The generated naming is repetitive, which makes manual edits risky. There are gaps and non-monotonic areas, such as scratch and voice wakeup ranges, so consumers should not infer contiguous layout beyond explicitly listed symbols. The file has no type checking, bounds checking, or register access abstraction.

## Test/Build Signals

Build coverage comes from compiling drivers that include this header. Useful signals include unresolved macro errors after renames, sparse or compiler warnings in consumers, and runtime audio failures around DMA start, interrupt acknowledgment, or I2S bring-up. There are no local unit tests or self-checks in the header itself.
