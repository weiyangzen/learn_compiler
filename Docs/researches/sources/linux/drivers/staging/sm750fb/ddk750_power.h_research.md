# Research: sources/linux/drivers/staging/sm750fb/ddk750_power.h

## Purpose
`ddk750_power.h` declares SM750 power-management and gate-control APIs. It defines CRT DPMS states, provides a DAC power macro, and exposes helpers for chip power mode and engine gate control.

## Important APIs/Data Structures
- `enum dpms` defines `CRT_DPMS_ON`, `CRT_DPMS_STANDBY`, `CRT_DPMS_SUSPEND`, and `CRT_DPMS_OFF`.
- `set_DAC(off)` is a macro that updates `MISC_CTRL_DAC_POWER_OFF` in `MISC_CTRL` via `peek32()`/`poke32()`.
- `ddk750_set_dpms()` applies the DPMS state.
- `sm750_set_power_mode()` selects chip power mode.
- `sm750_set_current_gate()` writes the active gate register.
- `sm750_enable_2d_engine()`, `sm750_enable_dma()`, `sm750_enable_gpio()`, and `sm750_enable_i2c()` toggle individual engine gates.

## Control Flow
The header has no normal function bodies other than the `set_DAC` macro. Calling `set_DAC(off)` expands to a read-modify-write of the DAC power-off bit. Other declared behavior is implemented in `ddk750_power.c`.

## Dependencies
The macro depends on register constants from `ddk750_reg.h` and MMIO helpers from `ddk750_chip.h`; users normally include this header through `ddk750.h` or alongside the chip/register headers. The enum values must match the hardware DPMS bit encoding used in the implementation.

## Integration Points
`ddk750_display.c` uses `set_DAC()` and `ddk750_set_dpms()` while applying display output requests. `ddk750_chip.c` uses power-mode and gate helpers during hardware initialization and engine shutdown. Higher-level framebuffer code can call engine gate helpers around acceleration, DMA, GPIO, or I2C use.

## Risks
- `set_DAC` is a statement macro with braces but no `do { } while (0)` wrapper, so it can behave poorly in some conditional contexts.
- The macro argument is written directly into the masked field and should be a hardware-encoded bit value, not a boolean abstraction unless the caller maps it correctly.
- Gate operations are not synchronized by the API; callers coordinating multiple engines need external locking.
- DPMS enum values are hardware encodings and should not be reordered.

## Test/Build Signals
- Build coverage should catch missing register or MMIO helper definitions.
- Macro-use review should avoid `if (...) set_DAC(...); else ...` patterns that can be affected by the braced macro form.
- Hardware tests should verify DAC off/on and DPMS states through display output changes.
- Gate-control tests should verify each public helper changes only its intended bits.
