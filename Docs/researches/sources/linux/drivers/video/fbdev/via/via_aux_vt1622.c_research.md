# Research: sources/linux/drivers/video/fbdev/via/via_aux_vt1622.c

## Purpose
This file probes for VIA VT1622(M) digital TV encoder devices on auxiliary I2C buses.

## Important APIs/Data Structures
It defines private `probe()` and public `via_aux_vt1622_probe()`. Successful matches register a `struct via_aux_drv` named `"VT1622(M) Digital TV Encoder"`.

## Control Flow
The public function probes addresses `0x20` and `0x21`. Each candidate reads register `0x1B` and accepts only value `0x03`, then logs and registers the aux driver.

## Dependencies
It depends on `via_aux.h` and I2C transfers through `via_aux_read()`.

## Integration Points
`via_aux.c` includes this probe in the shared discovery sequence. Registered devices become part of `via_aux_bus->drivers` for lifetime management.

## Risks
One-byte detection is fragile. The file has no configuration hooks, so detecting the encoder does not make TV output functional by itself.

## Test/Build Signals
Build confirms the symbol declared in `via_aux.h`. Runtime validation should test both possible addresses and verify no spurious registration on non-VT1622 devices.
