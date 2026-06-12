# Research: sources/linux/drivers/staging/sm750fb/ddk750_power.c

## Purpose
`ddk750_power.c` implements SM750 display power management, chip power-mode selection, and hardware engine gate control. It controls CRT DPMS state, chooses mode-specific gate registers, and enables/disables 2D, DMA, GPIO, and I2C gates.

## Important APIs/Data Structures
- `ddk750_set_dpms()` applies a `enum dpms` state to either `CRT_DISPLAY_CTRL` on SM750LE or `SYSTEM_CTRL` on other chips.
- `get_power_mode()` reads `POWER_MODE_CTRL`, returning mode 0 for SM750LE.
- `sm750_set_power_mode()` programs mode 0, mode 1, or sleep in `POWER_MODE_CTRL` for non-LE chips.
- `sm750_set_current_gate()` writes the supplied gate bitfield to `MODE1_GATE` or `MODE0_GATE` depending on current power mode.
- `sm750_enable_2d_engine()`, `sm750_enable_dma()`, `sm750_enable_gpio()`, and `sm750_enable_i2c()` set or clear corresponding bits in the current gate register.

## Control Flow
DPMS selection branches on chip type because SM750LE stores DPMS bits in CRT display control while other chips use system control bits. Power mode changes first mask out mode bits, skip entirely on SM750LE, select a requested mode value, adjust oscillator/validation clock bits depending on sleep vs. active mode, and write the result. Gate helpers read `CURRENT_GATE`, modify the requested engine bits, then call `sm750_set_current_gate()` to write through the correct mode gate register.

## Dependencies
The file depends on `ddk750_chip.h` for chip type and MMIO helpers, `ddk750_reg.h` for power/gate bit definitions, and `ddk750_power.h` for public enums/prototypes.

## Integration Points
`ddk750_chip.c` calls these functions during hardware init to set power mode, enable display/local memory gates, and disable engines. `ddk750_display.c` uses `ddk750_set_dpms()` and the `set_DAC` macro from the header while applying logical outputs. Other SM750 helper code can enable I2C or GPIO gates before accessing those engines.

## Risks
- `sm750_set_power_mode()` silently ignores invalid mode values after clearing existing mode bits in the local `ctrl` value; the final write may keep no recognized mode bits except default hardware interpretation.
- SM750LE ignores power-mode changes, so callers must not assume sleep/mode switching works on that variant.
- Gate helpers perform read-modify-write without locking; concurrent gate updates can lose bits.
- `CURRENT_GATE` must resolve correctly for the active power mode and chip variant.

## Test/Build Signals
- Build coverage should catch register macro changes and enum drift.
- Hardware tests should confirm DPMS states on SM750LE and non-LE hardware.
- Gate tests should verify 2D, DMA, GPIO, and I2C bits are set/cleared without disturbing unrelated gates.
- Suspend/resume or blanking tests should cover power-mode transitions and display recovery.
