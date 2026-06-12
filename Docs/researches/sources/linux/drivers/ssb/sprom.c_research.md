# Research: sources/linux/drivers/ssb/sprom.c

## Purpose
Supplies common SPROM helpers for showing/storing raw SPROM contents through sysfs-style attributes, registering architecture fallback SPROM providers, and checking SPROM availability.

## Important APIs/Data Structures
`ssb_attr_sprom_show()` reads a bus SPROM via a caller callback and formats it as byte-swapped hex. `ssb_attr_sprom_store()` parses hex input, verifies CRC through a callback, freezes SSB devices, writes via callback, then thaws devices. `ssb_arch_register_fallback_sprom()` and `ssb_fill_sprom_with_fallback()` manage an architecture callback for missing PCI SPROM data. `ssb_is_sprom_available()` checks ChipCommon capabilities on newer PCI-attached devices.

## Control Flow
Show allocates a `u16` buffer sized by `bus->sprom_size`, takes `bus->sprom_mutex` interruptibly, invokes the reader, formats output, and frees memory. Store allocates, parses exact-length hex, validates CRC, locks, freezes devices, writes SPROM, thaws devices, unlocks, and returns either the write error, validation error, or original byte count.

## Dependencies
Uses SSB private freeze/thaw APIs, `struct ssb_bus` SPROM fields, Linux string/ctype parsing helpers, and caller-provided bus-specific SPROM read/write/CRC callbacks.

## Integration Points
PCMCIA and PCI-facing code can reuse the generic sysfs show/store path while supplying transport-specific raw access. Architecture code can provide fallback SPROM contents consumed by SSB initialization.

## Risks
Hex parsing requires exact word-count length after trailing whitespace stripping. SPROM writes can take seconds and depend on successful freeze/thaw; thaw failures are logged but the write result may already have occurred. The fallback provider is a single global pointer and cannot be replaced once registered.

## Test/Build Signals
No local build was run for this research note. Build signals are the Kconfig/Makefile selection path for `sources/linux/drivers/ssb/sprom.c`, successful compilation under the relevant config, and runtime probe logs from the bus/device registration path.
