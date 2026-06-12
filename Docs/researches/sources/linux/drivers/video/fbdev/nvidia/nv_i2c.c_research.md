# Research: sources/linux/drivers/video/fbdev/nvidia/nv_i2c.c

## Purpose
`nv_i2c.c` implements bit-banged I2C/DDC buses for NVIDIA fbdev. It lets the driver read monitor EDID over display connector GPIO lines and optionally fall back to firmware EDID for connector 1.

## Important APIs/Data Structures
The exported APIs are `nvidia_create_i2c_busses()`, `nvidia_delete_i2c_busses()`, and `nvidia_probe_i2c_connector()`. Each bus is represented by `struct nvidia_i2c_chan`, which embeds `struct i2c_adapter`, `struct i2c_algo_bit_data`, a DDC base register, and a back pointer to `struct nvidia_par`. GPIO callbacks manipulate SCL/SDA through `NVReadCrtc()` and `NVWriteCrtc()`.

## Control Flow
`nvidia_create_i2c_busses()` initializes three channels, chooses DDC base registers based on `reverse_i2c`, and calls `nvidia_setup_i2c_bus()` for each. Setup fills adapter fields, installs bit-bang callbacks, raises SCL/SDA, delays briefly, and registers with `i2c_bit_add_bus()`. `nvidia_probe_i2c_connector()` reads EDID from the selected adapter with `fb_ddc_read()`; if connector 1 has no EDID, it duplicates firmware EDID from `fb_firmware_edid()`. Deletion iterates channels and removes registered adapters.

## Dependencies
The file depends on the I2C core, i2c-algo-bit, fbdev DDC helpers from `../edid.h`, PCI device parenting, NVIDIA CRTC register accessors, and `GFP_KERNEL` allocation for firmware EDID duplication.

## Integration Points
`NVCommonSetup()` creates buses, probes connector 1 and connector 2 EDID through this API, and deletes buses during probe failure or driver removal. `nv_proto.h` provides stubs when `CONFIG_FB_NVIDIA_I2C` is disabled, so the rest of the driver can call the same names.

## Risks
Connector numbering is one-based but indexes `par->chan[conn - 1]`, so callers must pass valid values. DDC base selection is chipset/board dependent and may require `reverse_i2c`. Failed bus registration clears `chan->par`, preventing later deletion but also suppressing EDID probing. Very short timeouts can fail on marginal DDC lines.

## Test/Build Signals
Build requires `CONFIG_FB_NVIDIA_I2C`, I2C bit-bang support, and fbdev EDID helpers. Runtime signals include debug logs for registered buses and warnings for failed registration. Tests should verify adapter registration/removal, EDID read success on both connectors, reverse I2C behavior, and firmware EDID fallback for connector 1.
