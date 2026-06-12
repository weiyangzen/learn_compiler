# Research: sources/linux/drivers/media/rc/ir-rcmm-decoder.c

## Purpose
This file implements software decode/encode for RC-MM protocols with 12-, 24-, and 32-bit payload lengths.

## Important APIs/Data Structures
The handler is `rcmm_handler`. Important routines are `ir_rcmm_decode()`, `rcmm_mode()`, `rcmm_miscmode()`, `ir_rcmm_rawencoder()`, and `ir_rcmm_encode()`. Decoder state is stored in `dev->raw->rcmm`; `rcmmspace[]` maps two-bit symbols to space durations.

## Control Flow
Decode starts on the prefix pulse, expects a low space and bump pulse, then reads each symbol as a two-bit value from the following space length. If a value is invalid before 32 bits, `rcmm_miscmode()` can complete a 12- or 24-bit frame. A completed 32-bit frame computes toggle depending on mode and emits `RC_PROTO_RCMM32`. Encoding writes the prefix, all two-bit symbols, and a terminating pulse/space.

## Dependencies
It depends on rc-core raw private state, timing helpers, pulse/space raw generation, enabled protocol masks, and module registration.

## Integration Points
The handler registers `RC_PROTO_BIT_RCMM32`, `RC_PROTO_BIT_RCMM24`, and `RC_PROTO_BIT_RCMM12` for raw receivers. It emits decoded keys with `rc_keydown()`.

## Risks
The 12/24-bit paths are detected by invalid symbol timing rather than a separate trailer, so malformed signals can be misclassified. Toggle handling for RCMM32 depends on the mode bits in the accumulated raw data.

## Test/Build Signals
Validation should include all three lengths, disabled-protocol masks, invalid symbol termination, toggle extraction, and encoder output for each variant.
