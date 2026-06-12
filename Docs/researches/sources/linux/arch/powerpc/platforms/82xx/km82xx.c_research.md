# Research: sources/linux/arch/powerpc/platforms/82xx/km82xx.c

## Purpose
This is the Keymile km82xx board file. It initializes CPM2, applies the SIU18 snoop erratum workaround, configures board-specific pinmux/clock routing, and publishes OF platform devices.

## Important APIs/Data Structures
The file centers on `km82xx_pins[]`, `init_ioports()`, and the `define_machine(km82xx)` descriptor. It also uses the common PQ2 restart helper and CPM2 PIC initialization.

## Control Flow
Setup reports progress, resets CPM2, clears the problematic BCR bit, programs CPM pins for SMC/SCC/FCC/USB/SPI/I2C roles, configures CPM clock routing, and forces specific USB-related GPIO data bits. Device publication simply probes children of `simple-bus`.

## Dependencies
Depends on CPM2 register helpers, OF platform probing, QE/FSL SoC support included by headers, and the common PQ2 restart path.

## Integration Points
Acts as the machine descriptor for `keymile,km82xx`, with interrupts served through CPM2 PIC and restarts through `pq2_restart`.

## Risks
The board setup hardcodes a large pin/clock map and assumes particular external wiring, especially around USB and optional I2C-on-CPM. Divergent board revisions would need new quirks rather than this generic table.

## Test/Build Signals
Build signals are the machine descriptor and CPM2 linkage. Runtime indicators are progress output and successful CPM2 interrupt bring-up.
