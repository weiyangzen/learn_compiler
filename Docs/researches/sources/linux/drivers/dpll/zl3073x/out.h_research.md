# Research: sources/linux/drivers/dpll/zl3073x/out.h

## Purpose
This header defines the cached representation of one output block and publishes inline helpers that decode signal format, enablement, differential mode, N-div mode, and attached synth selection.

## Important APIs/Data Structures
`struct zl3073x_out` stores config fields (`div`, `width`, `esync_n_period`, `esync_n_width`, `phase_comp`, `mode`) and invariant `ctrl`. Public APIs are the fetch/get/set functions plus inline helpers such as `zl3073x_out_clock_type_get/set()`, `zl3073x_out_signal_format_get()`, `zl3073x_out_is_diff()`, `zl3073x_out_is_enabled()`, `zl3073x_out_is_ndiv()`, and `zl3073x_out_synth_get()`.

## Control Flow
The header itself contributes no standalone flow, but its helpers are central to pin-registration filtering, frequency calculations, output enable checks, and eSync/N-div capability decisions.

## Dependencies
It depends on `regs.h` for masks and constants and on kernel bitfield helpers. `struct zl3073x_dev` is forward-declared for function prototypes.

## Integration Points
`out.c`, `core.h`, `prop.c`, and `dpll.c` all use these helpers to keep the hardware-to-logical mapping consistent.

## Risks
Signal-format decoding is easy to get wrong because several modes enable both pins, some enable only one side, and some overload the same fields for N-div/eSync behavior. Mistakes here would affect both reporting and set-path validation.

## Test/Build Signals
Compile use across multiple files is the main structural signal. Runtime confirmation comes from correct output-pin presence, enablement, and frequency/eSync calculations.
