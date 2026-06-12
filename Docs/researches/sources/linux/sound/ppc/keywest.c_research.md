# Research: sources/linux/sound/ppc/keywest.c

## Purpose
This file provides a small shared Keywest I2C binding layer for PowerMac audio codecs such as DACA and Tumbler. It registers an I2C driver, finds a suitable `mac-io` adapter, creates or captures an I2C client, and runs codec-specific client initialization.

## Important APIs/Data Structures
- Global `keywest_ctx` points to the active `struct pmac_keywest` descriptor; only one user is supported.
- `keywest_driver` matches `"MAC,tas3004"` and `"keywest"` clients.
- `snd_pmac_keywest_init()` registers the driver and scans adapters for a bindable client.
- `snd_pmac_tumbler_post_init()` calls the codec-specific `init_client()` after the client exists.
- `snd_pmac_keywest_cleanup()` unregisters the client and driver.

## Control Flow
Initialization rejects concurrent users, obtains adapter 0, stores context, adds the I2C driver, and returns early if an existing device already probed. Otherwise it walks consecutive I2C adapter numbers, calling `keywest_attach_adapter()` until a `mac-io` adapter accepts a newly created `"keywest"` client. Probe marks `keywest_probed`, fills the context client if needed, and stores client data. Cleanup unregisters the device and removes the driver if the context matches.

## Dependencies
The file depends on Linux I2C core APIs, ALSA logging through `sound/core.h`, and `struct pmac_keywest` from `pmac.h`. It assumes PowerMac I2C adapters are named with a `mac-io` prefix and numbered consecutively from zero.

## Integration Points
`daca.c` calls `snd_pmac_keywest_init()` and cleanup directly. Tumbler support, linked into the same module by the Makefile but outside this work item, uses `snd_pmac_tumbler_post_init()`. Codec-specific code supplies the I2C address, client init callback, and name through `struct pmac_keywest`.

## Risks
The file uses a single global context, so simultaneous Keywest-backed codecs are not supported. Error logging in the `i2c_add_driver()` failure path references `i2c->client->dev` even though `client` may be unset. Adapter scanning relies on legacy naming/numbering conventions and may fail on changed platform registration behavior.

## Test/Build Signals
Build requires I2C support. Runtime signals include successful driver registration, a bound Keywest/MAC,tas3004 client, codec init callback success, and cleanup without dangling I2C devices on module unload or card free.
