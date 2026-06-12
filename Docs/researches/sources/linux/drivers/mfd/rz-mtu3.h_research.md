# Research: sources/linux/drivers/mfd/rz-mtu3.h

## Purpose
This local header provides macro initializers for the MTU3 core's per-channel register-offset tables. It is an internal support file for `rz-mtu3.c`.

## Important APIs/Data Structures
The header defines `MTU_8BIT_CH_*`, `MTU_16BIT_CH_*`, and `MTU_32BIT_CH_*` macros. Each macro expands to a designated-initializer array keyed by logical register IDs such as `RZ_MTU3_TIER`, `RZ_MTU3_TCNT`, and `RZ_MTU3_TGRA`.

## Control Flow
There is no runtime control flow. The macros are expanded at compile time into the offset tables used by the exported read/write helpers in `rz-mtu3.c`.

## Dependencies
The macro indexes come from `linux/mfd/rz-mtu3.h`, which must be included by the C file before this local header is used. The header itself only provides internal macro definitions and an include guard.

## Integration Points
`rz-mtu3.c` uses these macros to define channel-specific 8-bit, 16-bit, and 32-bit offset arrays. Child drivers do not include this header directly; they use the exported helpers backed by those arrays.

## Risks
The macros assume that the logical enum indexes match the table dimensions in `rz-mtu3.c`. A missing initializer leaves zero in the array, which can become a real MMIO offset if a child requests an unsupported register. Macro edits therefore have direct hardware side effects.

## Test/Build Signals
Compile coverage catches syntax and missing-index errors. Functional testing is indirect through MTU3 counter/PWM child access on channels with different register layouts, especially channels 1, 5, and 8.
