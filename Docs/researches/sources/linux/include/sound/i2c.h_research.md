# Research: sources/linux/include/sound/i2c.h

## Purpose
This header defines ALSA's legacy internal I2C abstraction for sound cards. It models I2C buses and devices, bit-banged line operations, mid-level byte transfer operations, and locking helpers.

## Important APIs/Data Structures
`struct snd_i2c_device` stores bus membership, name, address flags, address, private value/data, and a free hook. `struct snd_i2c_bit_ops` abstracts start/stop, line direction, line set, and clock/data reads. `struct snd_i2c_ops` abstracts send, read, and address probe operations. `struct snd_i2c_bus` stores card ownership, bus name, lock, master/slave bus sharing, attached devices, low-level and mid-level ops, and private data. APIs include `snd_i2c_bus_create`, `snd_i2c_device_create`, `snd_i2c_device_free`, `snd_i2c_sendbytes`, `snd_i2c_readbytes`, and `snd_i2c_probeaddr`.

## Control Flow
A card driver creates a bus, optionally links it to a master bus sharing SCL/SCK, creates device descriptors, and performs byte transfers through mid-level ops. `snd_i2c_lock` locks the master bus if present, otherwise the local bus, so shared-clock devices serialize transfers.

## Dependencies
The header relies on ALSA card and Linux list/mutex types from includers. It does not include the generic Linux I2C subsystem; this is a separate legacy ALSA abstraction.

## Integration Points
Older sound-card drivers can use this layer to communicate with board-attached codec, mixer, or control chips without binding full Linux I2C client drivers.

## Risks
Because this is a custom I2C layer, it lacks many protections and integrations of the kernel I2C core. Shared-bus locking must be correct to avoid corrupt transfers. Device address width depends on `SND_I2C_DEVICE_ADDRTEN`.

## Test/Build Signals
Build signals are legacy drivers that include `sound/i2c.h`. Runtime signals include successful address probing, byte read/write transactions, correct locking across shared buses, and proper private free callbacks during card teardown.
