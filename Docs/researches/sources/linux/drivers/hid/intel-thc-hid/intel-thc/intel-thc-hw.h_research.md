# Research: sources/linux/drivers/hid/intel-thc-hid/intel-thc/intel-thc-hw.h

## Purpose
`intel-thc-hw.h` is the hardware register contract for Intel THC. It defines register offsets, bit masks, field masks, default values, PIO opcodes, SPI modes/frequency dividers, LTR encoding, interrupt parsing fields, and I2C sub-IP register definitions.

## Important APIs/Data Structures
The file is macro- and enum-driven. Register offsets cover THC common control, port control, SPI config/opcodes, interrupt status/enables, PIO sequencing, TXDMA/RXDMA/SWDMA PRD and control registers, counters, coalescing, display sync, and I2C configuration. Field masks use `BIT()` and `GENMASK()`. `enum thc_pio_opcode` defines SPI TIC, I2C TIC, I2C subsystem, and combined write-read PIO commands. `enum thc_spi_iomode` and `enum thc_spi_frq_div` define SPI bus programming values. `enum THC_I2C_SPEED_MODE` names standard, fast/plus, and high-speed I2C modes.

## Control Flow
There is no executable control flow. The header drives control flow in `intel-thc-dev.c` and `intel-thc-dma.c`: PIO helpers program SW sequence fields, interrupt setup uses enable/status masks, DMA helpers use PRD and pointer fields, SPI configuration uses frequency and opcode fields, and I2C sub-IP setup writes the I2C register offsets and masks defined here.

## Dependencies
The only direct include is `linux/bits.h`. Users also need Linux bitfield helpers when preparing or extracting field values from these masks.

## Integration Points
Every low-level THC register access in the listed Intel files depends on this header. It is the shared vocabulary between device initialization, interrupt dispatch, DMA programming, SPI bus setup, I2C sub-IP programming, LTR configuration, and wake/idle behavior.

## Risks
Register offset or mask mistakes produce silent hardware misconfiguration. Several comments mention hardware-specific units, such as LTR scale, SPI low-frequency divider behavior, I2C interrupt delay in 10 us units, and PRD address shifting in the DMA header; implementation code assumes these definitions are authoritative. Some spelling mistakes in comments do not affect behavior, but duplicate or similarly named masks can make review error-prone.

## Test/Build Signals
Build validation is mainly compile-time use of masks with `FIELD_PREP()` and `FIELD_GET()`. Runtime signals come indirectly through THC register programming: successful PIO completion, correct interrupt classification, working SPI frequencies, I2C sub-IP initialization, DMA pointer progress, and no unexpected transaction/fatal errors.
