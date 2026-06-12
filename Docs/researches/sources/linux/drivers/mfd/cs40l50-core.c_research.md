# Research: sources/linux/drivers/mfd/cs40l50-core.c

## Purpose
This file is the bus-independent MFD core for the Cirrus Logic CS40L50 haptic device. It owns common register-map geometry, reset and power sequencing, DSP firmware bring-up, top-level IRQ demultiplexing, runtime hibernate control, and creation of the `cs40l50-codec` and `cs40l50-vibra` child devices.

## Important APIs and Data Structures
The exported `cs40l50_regmap` describes a 32-bit, 4-byte-stride, big-endian regmap used by both I2C and SPI wrappers. `cs40l50_probe()` and `cs40l50_remove()` are the common entry and exit points invoked by bus front ends, and `cs40l50_pm_ops` exposes runtime suspend/resume hooks. `cs40l50_dsp_write()` is exported for child drivers that need to submit DSP queue commands and wait for queue acknowledgement.

The core uses `struct cs40l50` from `<linux/mfd/cs40l50.h>` for device, regmap, IRQ, GPIO, DSP, firmware, write-sequencer, lock, and revision state. `cs40l50_devs` declares the two MFD children. `cs40l50_reg_irqs`, `cs40l50_irq_chip`, and `cs40l50_irqs` map hardware interrupt bits to virtual IRQ names and handlers. The DSP path is described by `cs40l50_dsp_regions`, `client_ops`, and write-sequencer controls for standby, active, and power-on sequences.

## Control Flow
Probe initializes the lock, gets an optional reset GPIO, enables the `vdd-io` supply, pulses reset, waits for the control port, validates device and revision IDs, initializes the HALO DSP object, enables runtime PM, configures the regmap IRQ chip, then starts an asynchronous firmware request for `CS40L50_FW`. When the firmware arrives, `cs40l50_request_firmware()` requests the optional wavetable binary `CS40L50_WT`, and `cs40l50_dsp_bringup()` resets and powers the DSP using the firmware pair.

DSP reset is serialized under `cs40l50->lock`: stop and power down any previous DSP instance, send shutdown, power up with `cs_dsp_power_up()`, send system reset and prevent-hibernate commands, then run the DSP. The DSP post-run callback locates firmware controls for the write sequences, applies internal V_AMP and IRQ-mask overrides both directly and into the power-on write sequence, and finally registers the codec and vibra MFD children.

IRQ initialization installs a regmap IRQ chip over the parent IRQ, obtains virtual IRQs for DSP queue and hardware fault sources, and requests threaded handlers. The DSP queue handler drains queue entries by comparing write/read pointers, logging payloads and advancing the read pointer with wraparound. Hardware fault handlers log named errors and issue a two-write error-release sequence.

Runtime suspend writes `CS40L50_ALLOW_HIBER` directly to the DSP queue; runtime resume uses `cs40l50_dsp_write()` to prevent hibernation and wait for acknowledgement. Remove drives reset high.

## Dependencies
The file depends on Linux MFD core, regmap IRQ, regulator, GPIO, runtime PM, firmware loading, and the Cirrus `cs_dsp`/WMFW HALO support. It also depends on CS40L50 register and state definitions in `<linux/mfd/cs40l50.h>`, with the bus wrappers responsible for allocating `struct cs40l50`, setting `dev`/`irq`, creating the regmap, and calling `cs40l50_probe()`.

## Integration Points
This core is shared by `cs40l50-i2c.c` and `cs40l50-spi.c`. Its MFD children bind to separate codec and vibra drivers by platform name; the vibra child uses the exported DSP write helper and parent regmap for force-feedback commands. Firmware files are required for full device bring-up, and child device creation is deferred until after DSP firmware has run and post-run configuration succeeds.

## Risks
Child devices do not appear until asynchronous firmware loading and DSP run complete, so downstream drivers can be absent even when the bus device probed successfully. `cs40l50_dsp_write()` retries failed writes to handle hibernation, but permanent bus errors or missing acknowledgements become probe/runtime failures. The IRQ table assumes regmap IRQ indices align with the local `cs40l50_irqs` order. Fault release is shared for multiple hardware errors, so changes to error bits or release semantics need careful validation. Runtime suspend writes the hibernate command without ACK polling, unlike resume.

## Test/Build Signals
Build coverage should include the common core plus at least one bus wrapper so exported symbols and `cs40l50_pm_ops` resolve. Runtime signals include device ID/revision readout, successful firmware requests for `cs40l50.wmfw`/`cs40l50.bin` equivalents, the log of loaded RAM effects, creation of `cs40l50-codec` and `cs40l50-vibra`, regmap IRQ registration, DSP queue ACK behavior, and runtime PM hibernate/prevent-hibernate transitions.
