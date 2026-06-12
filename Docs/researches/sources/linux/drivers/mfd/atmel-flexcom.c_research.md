# Research: sources/linux/drivers/mfd/atmel-flexcom.c

## Purpose
Configures an Atmel/Microchip Flexcom block into one operating mode and populates its child bus/function nodes. Flexcom can expose USART, SPI, or TWI functionality, but only one selected mode is clocked.

## Important APIs/Data Structures
- `struct atmel_flexcom` stores MMIO base, selected operation mode, and clock.
- `FLEX_MR_OPMODE()` encodes the selected mode into the mode register.
- `atmel_flexcom_probe()` reads `atmel,flexcom-mode`, maps registers, enables the clock, writes the mode, disables the clock, and populates children.
- `atmel_flexcom_resume_noirq()` restores mode after low-level resume.

## Control Flow
Probe validates the firmware mode against DT binding constants, maps the first MMIO resource, gets the module clock, briefly enables it to write `FLEX_MR`, disables it, and calls `devm_of_platform_populate()` so the child described in DT can bind. Resume-noirq repeats the mode-register write.

## Dependencies
Depends on platform resources, OF, child node population, clock framework, MMIO accessors, and `dt-bindings/mfd/atmel-flexcom.h`.

## Integration Points
The selected child peripheral driver consumes the actual USART/SPI/TWI registers after the parent chooses the hardware mux mode. PM restore ensures children see the same mode after suspend.

## Risks
Wrong firmware mode makes unrelated child registers inaccessible or read as zero. Failure to restore mode early enough during resume can break child drivers. The parent does not validate that child nodes match the selected mode.

## Test/Build Signals
Build with Atmel Flexcom and relevant child bus drivers. Runtime tests should cover each legal mode, invalid property rejection, child OF population, and suspend/resume mode restoration.
