# Research: sources/linux/drivers/platform/cznic/turris-omnia-mcu.h

## Purpose
This header defines the shared private state and feature-registration interface for the Turris Omnia MCU driver family.

## Important APIs/Data Structures
`struct omnia_mcu` is the central state object containing the I2C client, MCU type, feature bitmap, board identity, and conditional fields for GPIO/IRQ, RTC wakeup, watchdog, TRNG, and keyctl signing. It also defines public crypto lengths for the MCU public key and signature.

The header declares optional registration functions such as `omnia_mcu_register_gpiochip`, `omnia_mcu_register_keyctl`, `omnia_mcu_register_sys_off_and_wakeup`, `omnia_mcu_register_trng`, and `omnia_mcu_register_watchdog`, with no-op inline stubs when features are disabled.

## Control Flow
The base driver includes this header, allocates `struct omnia_mcu`, and calls the registration functions in probe. Conditional fields and stubs make that sequence compile for many Kconfig combinations.

## Dependencies
The header depends on kernel types for completions, GPIO, hwrng, interrupts, mutexes, watchdogs, workqueues, Ethernet addresses, and optional RTC/I2C forward declarations.

## Integration Points
All Turris Omnia MCU feature files include this header to share state layout and cross-feature APIs. GPIO additionally exposes `omnia_mcu_request_irq` for TRNG and keyctl interrupt consumers.

## Risks
The structure is a cross-file private ABI; changing conditional fields or registration signatures requires coordinated updates across all feature files. Some no-op stubs make disabled features look successful to the base probe, so tests must include enabled configs to cover real failure paths.

## Test/Build Signals
Build all feature combinations to verify conditional fields and stubs. Runtime tests should focus on the C files, but compile coverage should catch missing declarations, feature guard mismatches, and unresolved optional symbols.
