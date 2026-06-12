# Research: sources/linux/drivers/mfd/mxs-lradc.c

## Purpose
This file is the MFD parent driver for Freescale i.MX23/i.MX28 Low Resolution ADC blocks. It splits the shared LRADC hardware into ADC and optional touchscreen child devices with SoC-specific IRQ resources.

## Important APIs and Data Structures
IRQ enums describe MX23 and MX28 interrupt numbers. Resource arrays define ADC and touchscreen memory/IRQ resources for each SoC. `mx23_cells[]` and `mx28_cells[]` define `mxs-lradc-adc` and `mxs-lradc-ts` child cells. `struct mxs_lradc` state, from the public LRADC header, stores SoC type, clock, touchscreen wiring, and buffer virtual-channel policy.

## Control Flow
Probe allocates LRADC state, reads the matched SoC type, gets and enables the clock, parses optional `fsl,lradc-touchscreen-wires`, validates 4-wire or i.MX28-only 5-wire touchscreen support, stores driver data, copies the platform memory resource into the selected child resource arrays, registers the ADC child, and registers the touchscreen child only when touchscreen wiring was configured. Remove disables the clock.

## Dependencies
The file depends on platform devices, OF match data, clocks, MFD core, and public `linux/mfd/mxs-lradc.h` definitions.

## Integration Points
ADC and touchscreen child drivers bind to `mxs-lradc-adc` and `mxs-lradc-ts`. Both receive the same MMIO resource and different IRQ resource subsets. The parent clock remains enabled for children until remove.

## Risks
The static resource arrays are modified at probe time, so multiple LRADC instances would share overwritten memory resources. If touchscreen child registration fails after ADC registration, devm cleanup removes children later but the clock is disabled immediately through the error path. The memory resource absence returns `-ENOMEM`, though `-ENXIO` might describe it more accurately.

## Test and Build Signals
Build with i.MX23/i.MX28 LRADC ADC and touchscreen child drivers. Runtime validation includes clock enable, ADC child probing without touchscreen property, 4-wire touchscreen registration, rejection of unsupported wire counts, and i.MX28-specific 5-wire support.
