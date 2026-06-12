# Research: sources/linux/arch/mips/pic32/pic32mzda/early_pin.h

## Purpose
This header defines the lightweight PPS function and pin identifiers used by the early PIC32MZDA pin-mux code. It acts as the contract between `early_console.c` and `early_pin.c`.

## Important APIs/data structures
- Input PPS function enum entries such as `IN_FUNC_U2RX`, `IN_FUNC_U6RX`, and timer/interrupt variants.
- Input pin constants like `IN_RPB0`, `IN_RPG9`, and many others encoded as small hardware selector values.
- Output pin enum entries such as `OUT_RPG9`, `OUT_RPB8`, etc.
- Output function constants like `OUT_FUNC_U2TX` and `OUT_FUNC_U6TX`.
- Prototypes `pic32_pps_input()` and `pic32_pps_output()`.

## Control flow
There is no runtime logic in the header. It establishes the enum/constant namespace that callers use to request temporary PPS routing in early boot.

## Dependencies
- Included by `early_pin.c` and `early_console.c`.
- Relies on the implementation tables in `early_pin.c` matching these identifiers.

## Integration points
- The chosen identifiers let `early_console.c` express UART routing abstractly without embedding PPS register offsets directly.
- Also documents the intentionally narrow scope of this temporary early-boot interface.

## Risks
- Several output function macros reuse the same numeric values by hardware bank; that is valid for the hardware model but easy to misuse if callers treat them as globally unique.
- Because the constants are hand-maintained, any mismatch with `early_pin.c` tables or silicon documentation would silently misroute pins.

## Test/build signals
- Build success ensures the early pin and console code agree on the symbol names.
- Runtime validation comes indirectly through functioning early UART output on the configured pins.
