# Research: sources/linux/drivers/gpio/gpio-max3191x.c

## Purpose
This SPI driver exposes Maxim MAX3191x industrial serializers as input-only GPIO expanders. It supports daisy-chained chips, optional 16-bit status-byte mode with CRC/fault diagnostics, optional fault GPIOs, and per-chip debounce GPIO controls.

## Important APIs/Data Structures
`struct max3191x_chip` stores the gpiochip, lock, daisy-chain count, selected mode, optional GPIO descriptor arrays for modesel/fault/db0/db1, SPI message/transfer, diagnostic bitmaps, and undervoltage-ignore flag. Key APIs include `max3191x_readout_locked`, single and multiple get callbacks, `max3191x_set_config`, optional GPIO-array acquisition, and probe/remove.

## Control Flow
Probe reads `#daisy-chained-devices`, allocates diagnostic bitmaps and SPI RX buffer, obtains optional GPIO arrays, chooses 8-bit or 16-bit mode from properties, drives modesel pins, configures debounce/fault options, builds a one-transfer SPI message, initializes the input-only gpiochip, and registers it. Reads perform a full daisy-chain SPI transfer, validate status/CRC/faults per chip, and then return requested bits unless the chip is faulting.

## Dependencies
It depends on SPI, GPIO consumers, CRC8 helpers, bitmap helpers, device properties, mutexes, and gpiolib.

## Integration Points
OF compatibles and SPI IDs cover `max31910`, `max31911`, `max31912`, `max31913`, `max31953`, and `max31963`. Properties include `maxim,modesel-8bit`, `maxim,ignore-undervoltage`, `maxim,*-gpios`, and `#daisy-chained-devices`.

## Risks
Any faulting chip returns `-EIO` for GPIOs on that chip, which is correct for integrity but can surprise consumers. Optional GPIO array counts must be either one shared descriptor or one per chip; invalid arrays are ignored. Status mode assumes all daisy-chained chips use the same mode and power condition.

## Test/Build Signals
Build signals are SPI driver registration and CRC table initialization through custom module-driver registration. Runtime tests should cover 8-bit and 16-bit modes, CRC/fault/undervoltage handling, shared versus per-chip debounce GPIOs, `get_multiple`, daisy-chain indexing, and cleanup via `gpiochip_remove`.
