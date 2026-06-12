# Research: sources/linux/include/linux/mfd/kempld.h

## Purpose
This header defines the Kontron PLD MFD register interface, version/feature decoding, platform hooks, parent state, locking helpers, and indexed I/O read/write accessors.

## Important APIs/Data Structures
Register constants cover indexed I/O ports, mutex key, version/build/feature/spec registers, IRQ registers, configuration bits, and clock/type values. `struct kempld_info` stores decoded version/spec/build/type data. `struct kempld_device_data` stores mapped I/O registers, PLD clock, feature mask, device, decoded info, and mutex. `struct kempld_platform_data` supplies clock, GPIO base, I/O resource, hardware mutex callbacks, info callback, and cell-registration callback. APIs include `kempld_get_mutex`, `kempld_release_mutex`, and indexed `kempld_read8/write8/read16/write16/read32/write32`.

## Control Flow
The parent maps indexed I/O, obtains hardware/software mutexes before register access, decodes version/features, and registers child cells based on detected capabilities. Children use accessor functions to read/write indexed PLD registers.

## Dependencies
It relies on kernel device, mutex, resource, and MMIO types supplied by including code.

## Integration Points
Kontron watchdog, GPIO, I2C, UART, and interrupt-related child drivers share the feature mask and indexed accessors. Board-specific platform data can override mutex, info, and cell registration behavior.

## Risks
Indexed I/O requires strict serialization; missing mutex coverage can interleave index/data accesses. Feature bits gate child registration, so decoding errors create missing or invalid subdevices. Configuration bits such as BIOS write-protect and GPIO/I2C mux have platform-wide side effects.

## Test/Build Signals
Build signal is compilation of KEMPLD core and children. Runtime signals include decoded version string, correct feature mask, successful cell registration, serialized register access, GPIO/watchdog/I2C child operation, and IRQ register behavior.
