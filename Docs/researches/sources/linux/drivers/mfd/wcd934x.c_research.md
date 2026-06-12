# Research: sources/linux/drivers/mfd/wcd934x.c

## Purpose
This file implements the Qualcomm WCD934x SLIMbus MFD core driver. It powers and resets the codec, initializes a paged regmap, brings the chip out of reset when the SLIMbus device reports up, installs a regmap IRQ controller, and registers codec, GPIO, and SoundWire child devices.

## Important APIs/Data Structures
- `WCD934X_REGMAP_IRQ_REG()` builds regmap IRQ entries with edge-both type configuration metadata.
- `wcd934x_devices[]` declares child devices `wcd934x-codec`, `wcd934x-gpio`, and `wcd934x-soundwire`.
- `wcd934x_irqs[]` maps SLIMbus, headphone PA fault, MBHC, and SoundWire interrupts across four status registers.
- `wcd934x_regmap_irq_chip` defines status, mask, ack, and type-config register bases.
- `wcd934x_ranges[]` configures the paged/windowed register range for regmap.
- `wcd934x_bring_up()` reads chip IDs and writes the RPM/reset/power sequence.

## Control Flow
Probe allocates `struct wcd934x_ddata`, obtains the first OF IRQ, gets `extclk`, requests and enables five regulators, waits for BUCK/SIDO outputs to settle, obtains optional reset GPIO, toggles reset high after delays, stores driver data, and waits for SLIMbus status callbacks.

When SLIMbus status becomes `SLIM_DEVICE_STATUS_UP`, the driver initializes a SLIMbus regmap, runs `wcd934x_bring_up()`, adds the regmap IRQ chip with high-triggered parent IRQ flags, and registers MFD children. When status becomes down, it removes children. Driver remove disables regulators and removes MFD children.

## Dependencies
- SLIMbus core, regmap SLIMbus support, regmap-irq, regulators, clocks, GPIO descriptors, OF IRQ lookup, and MFD core.
- WCD934x register definitions and `struct wcd934x_ddata` from the WCD934x MFD headers.
- Child drivers for codec, GPIO, and SoundWire functions.

## Integration Points
- The parent SLIMbus device status controls when regmap and children become available.
- Child drivers share the parent regmap and IRQ domain installed by this core.
- OF-compatible strings on GPIO and SoundWire cells support child matching.
- Regulators and reset sequencing happen before SLIMbus-up child registration.

## Risks
- In `wcd934x_slim_probe()`, `dev_err_probe(ddata->dev, ...)` is used before `ddata->dev` is assigned on early IRQ failure; this appears unsafe and should likely use `dev`.
- Regulator acquisition uses non-devm `regulator_bulk_get()`, but some error paths after successful regulator get/enable do not release regulator handles before probe failure.
- `extclk` is acquired but not prepared/enabled in this file; clock usage may be delegated or incomplete depending on hardware requirements.
- `wcd934x_slim_status_up()` uses non-devm `regmap_init_slimbus()` and does not free the regmap on later bring-up or child-add failures in this file.

## Test/Build Signals
- Build requires SLIMbus, regmap, regulator, GPIO, clock, OF, and MFD support.
- Runtime logs include chip ID on bring-up and explicit errors for regmap allocation, bring-up, IRQ chip registration, child creation, IRQ/regulator/clock failures, and reset GPIO failures.
- Testing should cover regulator/reset timing, SLIMbus up/down cycles, IRQ type programming, child device creation/removal, and failure unwinding from each probe/status stage.
