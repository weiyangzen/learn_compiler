# Research: sources/linux/drivers/gpio/gpio-gw-pld.c

## Purpose
Gateworks I2C PLD GPIO expander driver exposing one 8-bit open-drain GPIO port over simple SMBus byte reads and writes.

## Important APIs and Data Structures
`struct gw_pld` stores the gpiochip, I2C client, and output shadow byte. The chip has one read register and one write register; a written one leaves the line high/input-like, while a zero drives it low.

## Control Flow
Probe allocates state, initializes an 8-line sleeping gpiochip, sets `I2C_M_IGNORE_NAK` because the PLD may not acknowledge reliably, initializes the output shadow to `0xff`, stores client data, and registers the gpiochip. Direction-input sets the output shadow bit and writes the byte. Direction-output updates the shadow according to requested value and writes it. Get reads one SMBus byte and returns the selected bit.

## Dependencies
Depends on I2C SMBus byte operations, GPIO core, OF/I2C matching, and sleeping GPIO semantics.

## Integration Points
I2C ID is `gw-pld`; OF compatible is `gateworks,pld-gpio`. The line model is open-drain, so input and high-output both write one to the shadow.

## Risks
`gw_pld_get8()` returns zero on I2C read error instead of propagating an error. The output shadow is not initialized to hardware by a write during probe, so it assumes reset state until the first direction/set call. No locking protects the shadow byte against concurrent GPIO operations.

## Test and Build Signals
Build requires I2C and GPIO support. Runtime validation should cover ignored NAK behavior, input/high-as-release semantics, low-output drive, readback, and concurrent set/direction behavior if multiple consumers use the expander.
