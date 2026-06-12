# Research: sources/linux/drivers/pcmcia/cirrus.h

## Purpose
This header defines register offsets and bit fields for Cirrus Logic PD67xx/PD68xx PCMCIA/CardBus controllers. It is a hardware-description header used by socket drivers that program these bridge chips.

## Important APIs/data structures
- Register offsets include `PD67_MISC_CTL_1`, `PD67_FIFO_CTL`, `PD67_MISC_CTL_2`, `PD67_CHIP_INFO`, `PD67_EXT_INDEX`, `PD67_EXT_DATA`, and PD6832-specific offsets.
- Helper register macros include `PD67_MEM_PAGE(n)`, `PD67_IO_OFF(w)`, and timing register macros `PD67_TIME_SETUP/CMD/RECOV(n)`.
- Bit definitions cover voltage, interrupt routing, DMA mode, FIFO state, timing scales, power-control mode, PCI/PCCard space, and bridge control.

## Control flow
The header has no direct control flow. Including drivers use these constants to read, mask, and write chip registers during detection, bridge setup, power control, timing configuration, and suspend/resume.

## Dependencies
It has no Linux include dependencies beyond preprocessor use. Its constants are tied to Cirrus PD6722, PD6730, and PD6832 register layouts.

## Integration points
The main integration point is yenta/PD6729-style socket-controller code that needs Cirrus-specific initialization and tuning. The constants complement generic Intel i82365-compatible ExCA definitions by covering Cirrus extension registers.

## Risks
Several bit names alias values differently across chip variants, such as `PD67_MC1_5V_DET` versus `PD67_MC1_MEDIA_ENA` and `PD67_MC2_LED_ENA` versus `PD67_MC2_FAST_PCI`. Callers must select definitions according to the detected chip. Misprogramming timing or power bits can cause card instability or electrical issues.

## Test/build signals
This header is validated by compilation of drivers that include it. Runtime signals are indirect: successful Cirrus bridge detection, stable memory/I/O windows, correct IRQ routing, and absence of timing/power regressions on PD67xx/PD68xx hardware.
