# Research: sources/linux/drivers/gpio/gpio-npcm-sgpio.c

## Purpose
This driver supports Nuvoton NPCM serial GPIO controllers. It models output SGPIOs first and input SGPIOs after them, with IRQ support only for the input range.

## Important APIs/Data Structures
`struct npcm_sgpio` stores the gpiochip, peripheral clock, irqchip, raw spinlock, MMIO base, parent IRQ, input/output counts, port counts, and per-input interrupt type cache. `struct npcm_sgpio_bank` maps each 8-bit bank to read, write, event-config, and event-status registers. Clock setup is described by `struct npcm_clk_cfg`.

## Control Flow
Probe reads `nuvoton,input-ngpios` and `nuvoton,output-ngpios`, validates both against 64, configures the shift clock, initializes ports, disables/clears events, configures the gpio IRQ chip, registers the gpiochip, and enables the SGPIO interface. GPIO reads choose write-data registers for outputs and read-data registers for inputs. The chained IRQ handler scans all event-status banks and dispatches input-line IRQs offset by `nout_sgpio`.

## Dependencies
The driver depends on platform MMIO resources, device-tree match data for NPCM750/NPCM845 clock divisors, a peripheral clock, raw spinlocks, and GPIO IRQ helpers.

## Integration Points
Device tree compatibles `nuvoton,npcm750-sgpio` and `nuvoton,npcm845-sgpio` select different shift-clock tables. GPIO consumers see one contiguous chip where offsets below `nout_sgpio` are output-only and higher offsets are input-capable IRQ lines.

## Risks
Offset translation is easy to break because IRQ hwirqs include the output range but hardware event registers are indexed from input zero. Interrupt mask/type writes temporarily disable the SGPIO engine, so locking around setup is important. Invalid input/output counts or unsupported APB-derived clock rates fail probe.

## Test/Build Signals
Build requires GPIO, clock, platform, and IRQ support. Runtime checks should verify correct `ngpio`, direction behavior across the output/input split, edge and level IRQ dispatch, and successful clock setup for the selected SoC.
