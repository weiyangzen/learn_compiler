# Research: sources/linux/arch/mips/pic32/pic32mzda/early_pin.c

## Purpose
This file provides a minimal early-stage PPS pin-mux implementation for PIC32MZDA. It allows early console code to route selected peripheral input/output functions before the full pinctrl driver is available.

## Important APIs/data structures
- `input_pin_reg[]`: maps abstract input PPS functions to hardware register offsets.
- `output_pin_reg[]`: maps abstract output pin IDs to hardware register offsets.
- `pic32_pps_input(int function, int pin)`: writes the input PPS selection.
- `pic32_pps_output(int function, int pin)`: writes the output PPS selection.

## Control flow
Each helper remaps the PPS register block, scans the corresponding mapping table linearly, and on match writes either the selected pin value or function code into the target register. If no table entry matches, the function falls through to `iounmap()` without programming anything. Notably, successful match paths return immediately and leave the remapped PPS window mapped.

## Dependencies
- Enumeration/constant definitions from `early_pin.h`.
- Direct MMIO access through raw writes and `ioremap()`.

## Integration points
- Used by `early_console.c` to wire UART pins during early boot.
- Designed explicitly as a temporary substitute for the proper pinctrl subsystem.

## Risks
- The file leaks the PPS mapping `ioremap()` on successful configuration because `iounmap()` is only reached on failure.
- Linear table searches are simple but inefficient and assume the enum/constant tables stay synchronized with hardware.
- There is no error reporting when a function or pin is unsupported.

## Test/build signals
- Correct early UART pin routing is the primary validation signal.
- The comment in `early_pin.h` makes clear this implementation is intentionally simplistic and only expected to function before full pinctrl initialization.
