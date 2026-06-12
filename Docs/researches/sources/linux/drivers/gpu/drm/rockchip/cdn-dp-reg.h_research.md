# Research: sources/linux/drivers/gpu/drm/rockchip/cdn-dp-reg.h

## Purpose
This header defines Cadence DP APB register offsets, firmware mailbox module/opcode values, bit fields, link/video/audio constants, enums, and function prototypes for the low-level Cadence DP implementation.

## Important APIs/data structures
Register groups cover APB/mailbox, audio decoder, source PIF, clock/reset domains, VIF, DP TX PHY, HPD, DP framer, stream MSA, global DPTX, AUX, crypto, and cipher blocks. Mailbox constants define module IDs and DP TX/general opcodes such as `DPTX_READ_DPCD`, `DPTX_GET_EDID`, `DPTX_TRAINING_CONTROL`, and `DPTX_SET_VIDEO`. Enums describe voltage swing, pre-emphasis, training pattern set, color depth, and BT colorimetry. Prototypes publish the `cdn_dp_*` functions implemented in `cdn-dp-reg.c`.

## Control flow
The header itself has no runtime flow. It supplies symbolic constants that shape mailbox packets and direct MMIO writes in `cdn-dp-reg.c`; callers in `cdn-dp-core.c` use only the exported function prototypes, not the raw mailbox helpers.

## Dependencies
It includes Linux bit operations and depends on `struct cdn_dp_device`, `struct audio_info`, and related shared types being visible through implementation includes. Many values correspond directly to Cadence firmware and hardware contracts.

## Integration points
This file is the contract between the DRM-facing Cadence DP core and the low-level register implementation. It also centralizes protocol constants so firmware command construction, video setup, training event parsing, and audio programming use consistent encodings.

## Risks
Incorrect register offsets or opcode values break firmware communication or program the wrong hardware block. Typographical compatibility is important because several constants are used in bit arithmetic and mailbox response parsing. The maximum link rate constant currently caps source capability at HBR2 (`DP_LINK_BW_5_4`).

## Test/build signals
Compile-time coverage comes from both Cadence DP C files including this header. Runtime signals include successful mailbox transactions, correct link training event decoding, proper video framer programming, and valid audio packet generation using the defined bit fields.
