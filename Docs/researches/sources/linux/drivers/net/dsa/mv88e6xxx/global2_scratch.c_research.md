# Research: sources/linux/drivers/net/dsa/mv88e6xxx/global2_scratch.c

## Purpose
`global2_scratch.c` implements indirect access to Global2 scratch/misc registers, exposes GPIO operations for 6352-style scratch GPIOs, controls external SMI GPIO muxing, and reads strap/configuration data that identifies the SERDES-capable port.

## Important APIs/data structures
The exported ops object is `mv88e6352_gpio_ops`. Public helpers include `mv88e6390_g2_scratch_gpio_set_smi()`, `mv88e6393x_g2_scratch_gpio_set_smi()`, and `mv88e6352_g2_scratch_port_has_serdes()`. Internal helpers read/write scratch registers and manipulate individual bits, GPIO data, direction, and pin-control fields.

## Control flow
Scratch reads write the target pointer to the scratch/misc register, then read back the data byte. Writes combine UPDATE, pointer, and data in one Global2 write. GPIO getters read bitfields from data or direction registers; setters update the relevant bit and write back. The 6390 SMI mux helper checks port 0 mode and NO_CPU strap interpretation before toggling NORMALSMI, while the 6393x variant uses the inverted layout directly. SERDES detection reads CONFIG_DATA3 and compares the selected strapped port with the requested port.

## Dependencies
The file depends on `chip.h`, `global2.h`, `mv88e6xxx_g2_read()`, `mv88e6xxx_g2_write()`, and state storage such as `chip->gpio_data`.

## Integration points
GPIO support calls the `mv88e6352_gpio_ops` callbacks from the driver GPIO glue. External SMI setup uses the SMI mux helpers when exposing or freeing GPIO pins. `pcs-6352.c` calls `mv88e6352_g2_scratch_port_has_serdes()` during PCS initialization to decide whether a C22 SERDES PCS exists on a port.

## Risks
`mv88e6352_g2_scratch_gpio_set_pctl()` masks `func` before shifting with a pre-shifted mask, which is sensitive to the expected range of `func`; malformed values can silently produce unexpected pin-control bits. GPIO data writes rely on `chip->gpio_data` shadow state instead of read-modify-write from hardware. SMI muxing returns `-EBUSY` for CPU-related port 0 modes, so setup must handle unavailable external SMI gracefully.

## Test/build signals
Runtime signals include GPIO get/set/direction/pin-control operations matching hardware pins, external SMI mux switching only on supported straps, and PCS initialization detecting the strapped SERDES port. Build signals include `mv88e6352_gpio_ops` and scratch helper prototypes resolving through `global2.h`.
