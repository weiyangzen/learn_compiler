# Research: sources/linux/drivers/reset/sti/reset-syscfg.h

## Purpose
Defines descriptor structures and macros for ST syscfg-backed reset controllers.

## Important APIs/Data Structures
`struct syscfg_reset_channel_data` describes a syscon compatible plus reset and ack regmap fields. `_SYSCFG_RST_CH()` and `_SYSCFG_RST_CH_NO_ACK()` initialize channels. `struct syscfg_reset_controller_data` groups channels and controller-level flags.

## Control Flow
The header contains no runtime logic. It defines the descriptor contract consumed by `reset-syscfg.c` and populated by `reset-stih407.c`.

## Dependencies
Includes device, regmap, and reset-controller headers. Uses `REG_FIELD()` to define single-bit fields.

## Integration Points
Included by STI reset descriptor and helper implementation files.

## Risks
The macros only describe single-bit reset and ack fields. Controllers with multi-bit sequences or delays would need an expanded descriptor format.

## Test/Build Signals
Build signal is successful compilation of STiH407 descriptors using the macros and controller-data type.
