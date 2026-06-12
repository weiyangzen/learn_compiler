# Research: sources/linux/drivers/net/ethernet/altera/altera_utils.c

## Purpose

This file implements small MMIO bit manipulation helpers for the Altera TSE driver. It centralizes read-modify-write and bit-test operations over device registers addressed by a base pointer and byte offset.

## Important APIs/Data Structures

- `tse_set_bit()` reads a 32-bit CSR, ORs in a mask, and writes it back.
- `tse_clear_bit()` reads a 32-bit CSR, clears a mask, and writes it back.
- `tse_bit_is_set()` returns `1` when any requested bit is set.
- `tse_bit_is_clear()` returns `1` when none of the requested bits is set.

The functions use the `csrrd32()` and `csrwr32()` inline helpers from `altera_tse.h`.

## Control Flow

Each helper performs exactly one 32-bit MMIO read. The setters then perform one 32-bit MMIO write with the modified value. The predicates return integer booleans without side effects beyond the read.

## Dependencies

The file depends on `altera_tse.h` for CSR access and `altera_utils.h` for the exported function declarations. It assumes callers provide a valid MMIO base pointer and a register offset compatible with 32-bit access.

## Integration Points

`altera_tse_main.c` uses these helpers when resetting the MAC, configuring RX/TX command status bits, and toggling command configuration bits such as promiscuous mode. The helpers are a thin utility layer rather than a standalone subsystem.

## Risks

The helpers do not lock around read-modify-write, so callers must hold the appropriate lock when a register can be modified concurrently. They operate on whole 32-bit registers and can lose unrelated bit updates if used without synchronization. They also do not validate offsets or mask values.

## Test/Build Signals

Build coverage validates the prototypes and CSR helper availability. Runtime signals are indirect: MAC reset polling, command configuration updates, and RX/TX command-status setup should behave correctly under paths that call these helpers.
