# Research: sources/linux/drivers/gpio/gpio-macsmc.c

## Purpose
This driver exposes Apple SMC PMU GPIO keys as a 64-line gpiolib provider. It supports reading inputs, reading/writing outputs, direction discovery, and valid-mask generation from the SMC key table.

## Important APIs/Data Structures
`struct macsmc_gpio` stores the device, parent `apple_smc`, gpiochip, and first SMC key index for GPIO keys. Command constants define SMC GPIO actions such as output, input, pin mode, IRQ mode, and direct config. `macsmc_gpio_key` builds `gPxx` keys, and `macsmc_gpio_nr` decodes key suffixes back into GPIO numbers.

## Control Flow
Probe finds the first GPIO key by binary searching the parent SMC key table, validates that at least one key falls within the 64-line range, fills a sleeping gpiochip, and registers it. The valid-mask callback walks SMC keys starting from `first_index` until keys exceed `gPff`, setting bits for decodable GPIO keys. Get direction first tries `CMD_PINMODE`, then falls back to IRQ mode probing for inputs.

## Dependencies
It depends on the Apple SMC MFD API, hex helpers, bitmap helpers, platform probing, and gpiolib.

## Integration Points
The OF compatible is `apple,smc-gpio`; it is an MFD child of the Apple SMC device. The gpiochip label is `macsmc-pmu-gpio`, and line validity is derived dynamically from parent SMC keys.

## Risks
Pin mode changes and IRQ configuration are intentionally not implemented. Direction detection relies on heuristic fallback because some configurations make `CMD_PINMODE` fail. Direct configuration command meanings are documented as unstable, so the driver avoids using them.

## Test/Build Signals
Build signals are Apple SMC MFD headers and platform driver registration. Runtime validation should cover SMC key binary search, valid-mask generation, invalid key handling, input and output read commands, output writes, and systems with no GPIO keys returning `-ENODEV`.
