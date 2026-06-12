# Research: sources/linux/include/linux/bcma/bcma_driver_chipcommon.h

## Purpose
This header defines BCMA ChipCommon and ChipCommon-B register maps, feature bits, PMU constants, flash descriptors, GPIO accessors, watchdog helpers, and support structures.

## Important APIs/Data Structures
It contains a large set of `BCMA_CC_*` register offsets and masks for ID, capabilities, GPIO, flash, OTP/SPROM, JTAG, UART, watchdog, clocking, PMU, NAND, and chip-specific controls. Key structures are `bcma_chipcommon_pmu`, optional flash descriptors, `bcma_serial_port`, `bcma_drv_cc`, and `bcma_drv_cc_b`. Public helpers include ChipCommon read/write/mask macros, PMU access macros, watchdog timer setup, ALP/bus clock queries, IRQ mask/status, GPIO operations, PLL/chipctl/regctl maskset functions, spur-avoid updates, and MII writes.

## Control Flow
BCMA setup reads capability registers, initializes PMU/flash/GPIO/watchdog state, then drivers use register macros to manipulate hardware. Optional substructures appear only under matching Kconfig symbols, so code paths are configuration-dependent.

## Dependencies
It depends on platform devices, Broadcom NAND platform data, GPIO chip support, spinlocks, and the main BCMA read/write helpers.

## Integration Points
BCMA SoC boot, serial port setup, flash registration, NAND/MTD, GPIO controller registration, watchdog drivers, PMU clock control, and chip-specific wireless workarounds use this header.

## Risks
Risks include using masks for the wrong chip revision, register access without GPIO locking, PMU core confusion, optional flash structure absence, and typo-sensitive register constants.

## Test/Build Signals
Build matrix should include BCMA flash, NAND, GPIO, MIPS, and watchdog options. Runtime signals include correct chip capabilities, clock rates, GPIO behavior, watchdog programming, and flash detection.
