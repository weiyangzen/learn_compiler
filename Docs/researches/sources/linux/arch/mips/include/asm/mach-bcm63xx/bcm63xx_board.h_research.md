# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_board.h

## Purpose
This header exposes the minimal BCM63xx board lifecycle API. It gives common entry points for board naming, PROM parsing, setup, and device registration without prescribing board-specific details in the interface itself.

## Important APIs/Data Structures
There are no structs. The API is `board_get_name()`, `board_prom_init()`, `board_setup()`, and `board_register_devices()`.

## Control Flow
The expected platform flow is early PROM parsing through `board_prom_init()`, machine-level setup through `board_setup()`, and then platform-device creation through `board_register_devices()`. `board_get_name()` provides a human-readable identifier for logging or later board-specific decisions.

## Dependencies
The header is self-contained, but its implementations necessarily depend on NVRAM, CPU detection, and the various BCM63xx device-registration headers.

## Integration Points
It is the top-level coordination interface for BCM63xx board support. Other BCM63xx headers define the device-specific registration hooks and hardware abstractions that `board_register_devices()` is expected to orchestrate.

## Risks
Because the contract is intentionally small, many semantics are by convention rather than by type. Return values and ordering matter, especially for `board_register_devices()`, but the header does not document failure policy.

## Test/Build Signals
Build validation is simple symbol resolution. Runtime signals are a plausible board name, correct PROM-derived configuration, successful board setup, and registration of the expected peripheral devices.
