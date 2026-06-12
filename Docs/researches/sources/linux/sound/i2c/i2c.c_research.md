# Research: sources/linux/sound/i2c/i2c.c

## Purpose
`i2c.c` provides ALSA's legacy generic I2C abstraction, including bus/device lifetime management and a bit-banged I2C implementation for old sound-card drivers.

## Important APIs/Data Structures
Exports include `snd_i2c_bus_create()`, `snd_i2c_device_create()`, `snd_i2c_device_free()`, `snd_i2c_sendbytes()`, `snd_i2c_readbytes()`, and `snd_i2c_probeaddr()`. It operates on `struct snd_i2c_bus`, `struct snd_i2c_device`, `struct snd_i2c_ops`, and bit-level `hw_ops`.

## Control Flow
Bus creation initializes lists, lock, card ownership, optional master/slave relationship, and default bit-bang ops. Device creation attaches an addressed device to a bus list. The bit-banged send/read paths generate start conditions, send 7-bit addresses, shift data bytes MSB-first, handle ACK/NACK, and emit stop conditions. Probe sends only an address and returns ACK status.

## Dependencies
The implementation depends on ALSA core device registration, Linux list/mutex/slab helpers, and hardware-specific bit callbacks supplied in `bus->hw_ops.bit`.

## Integration Points
Chip helpers such as CS8427, TEA6330T, PT2258, and older card drivers use this abstraction instead of the Linux I2C subsystem. The bus is registered as `SNDRV_DEV_BUS` so ALSA card teardown releases all child devices.

## Risks
10-bit I2C addresses are explicitly unsupported. Error handling depends on hardware callbacks behaving correctly. A failed send/read may call hardware stop rather than full stop sequencing. The abstraction is legacy and separate from modern kernel I2C, so adapter-level diagnostics are limited.

## Test/Build Signals
Build is requested by card-driver Makefiles. Runtime signals include successful `snd_i2c_probeaddr()` detection, expected byte counts from send/read, and proper cleanup of nested buses/devices on ALSA card removal.
