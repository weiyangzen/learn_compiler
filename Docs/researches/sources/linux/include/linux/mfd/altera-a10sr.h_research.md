# Research: sources/linux/include/linux/mfd/altera-a10sr.h

## Purpose
This header defines the MFD register contract for the Altera Arria10 MAX5 System Resource chip. It provides register addressing helpers, GPIO bit mapping helpers, system-controller register offsets, valid input/output bit ranges, and the core device state structure.

## Important APIs and Data Structures
`WRITE_REG_MASK` and `READ_REG_MASK` encode the device convention that write registers are even-addressed and read registers are odd-addressed. `ALTR_A10SR_BITS_PER_REGISTER` is eight. Helper macros compute register offsets and bit positions from GPIO numbers: `ALTR_A10SR_REG_OFFSET(X)`, `ALTR_A10SR_REG_BIT(X)`, `ALTR_A10SR_REG_BIT_CHG(X, Y)`, and `ALTR_A10SR_REG_BIT_MASK(X)`.

Register definitions cover version read, LEDs, pushbutton/DIP switch inputs and IRQ clear, power-good status, FMC/PCIe power enable, HPS reset, USB/QSPI reset, SFP controls, I2C master selection, warm reset, write key, and PMBus.

`struct altr_a10sr` contains the parent device and regmap.

## Control Flow
The MFD core provides a regmap-backed `struct altr_a10sr`. Child drivers use the offset helpers to map logical GPIO lines to register addresses and bits. Output control uses even write registers with valid output bits in the LED range, while input status and IRQ flag clear use the pushbutton/DIP switch register area.

## Dependencies
The header depends on completion/list/MFD core/regmap/slab headers through the expected implementation environment. It assumes consumers use regmap for IO and understand the device's paired read/write register convention.

## Integration Points
Integration points include the Arria10 system resource MFD core, GPIO-style LED/output control, pushbutton and DIP-switch input handling, power/reset control, SFP and I2C master selection, and board-management functions.

## Risks
The even/write and odd/read register convention is easy to violate if consumers hand-code offsets instead of using the helpers. GPIO valid ranges are split between input and output lines; callers must reject unsupported GPIO numbers. Reset and power enable registers can affect platform stability, so writes must be deliberate and often require board-specific sequencing.

## Test and Build Signals
Build signals include Altera A10SR MFD and child drivers compiling with the helper macros. Runtime signals include version register read success, correct LED/output bit writes, pushbutton/DIP switch reads in the valid input range, IRQ flag clearing through the designated register, and regmap traces showing even writes and odd reads where expected.
