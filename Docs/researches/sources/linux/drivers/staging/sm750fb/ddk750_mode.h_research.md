# Research: sources/linux/drivers/staging/sm750fb/ddk750_mode.h

## Purpose
`ddk750_mode.h` declares the SM750 display mode timing structure and the mode programming entry point. It is the public API for passing framebuffer timing data into the DDK register-programming layer.

## Important APIs/Data Structures
- `enum spolarity` represents positive (`POS`) or negative (`NEG`) sync/clock polarity.
- `struct mode_parameter` contains horizontal total, display end, sync start, sync width, and horizontal sync polarity.
- The same structure contains vertical total, display end, sync start, sync height, and vertical sync polarity.
- It also stores pixel clock, horizontal frequency, vertical frequency, and panel clock-phase polarity.
- `ddk750_set_mode_timing(struct mode_parameter *parm, enum clock_type clock)` programs timing for a clock target such as `PRIMARY_PLL` or `SECONDARY_PLL`.

## Control Flow
This header has no implementation control flow. Runtime behavior is in `ddk750_mode.c`, which interprets `mode_parameter` fields as register-ready timing values and uses the `clock` argument to decide between panel and CRT programming paths.

## Dependencies
The header includes `ddk750_chip.h` for `enum clock_type`, PLL-related definitions, and MMIO helper context. Callers must provide fully populated timing fields in the units expected by the implementation: pixel clock in Hz and timing fields in pixels or lines.

## Integration Points
Framebuffer mode setup code creates a `mode_parameter` from framebuffer/video mode data and calls `ddk750_set_mode_timing()`. The implementation uses `ddk750_chip.c` PLL helpers and writes display timing registers. Output selection in `ddk750_display.c` should match the clock/controller path selected here.

## Risks
- There is no validation in the type itself for range, ordering, or nonzero timing values.
- `enum spolarity` uses `0` for positive and `1` for negative; implementation treats any nonzero value as setting phase bits.
- Horizontal/vertical frequency fields are present but not used by `ddk750_mode.c`, which may mislead callers into expecting validation.
- Passing an unsupported `clock_type` results in no timing path in `program_mode_registers()`.

## Test/Build Signals
- Header compile tests should include this file independently through normal DDK includes.
- Mode-setting tests should validate caller conversion from framebuffer mode structures into `mode_parameter`.
- Static analysis should check all fields are initialized before calling `ddk750_set_mode_timing()`.
- Negative tests should verify invalid timing data is rejected by higher layers before reaching this API.
