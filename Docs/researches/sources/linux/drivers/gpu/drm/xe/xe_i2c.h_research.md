# Research: sources/linux/drivers/gpu/drm/xe/xe_i2c.h

## Purpose
`xe_i2c.h` defines the public Xe I2C support contract, including endpoint format, driver state, and no-op stubs for builds without I2C.

## Important APIs/Data Structures
`struct xe_i2c_endpoint` contains the endpoint cookie, capability flags, and up to three client addresses. `struct xe_i2c` stores the software fwnode, platform device, adapter, clients, bus notifier, deferred work, IRQ domain, adapter IRQ, endpoint copy, DRM device, and MMIO pointer.

The public functions are `xe_i2c_probe`, `xe_i2c_present`, IRQ reset/postinstall/handler helpers, and PM suspend/resume helpers. Constants include `XE_I2C_MAX_CLIENTS`, `XE_I2C_EP_COOKIE_DEVICE`, and `XE_I2C_EP_CAP_IRQ`.

## Control Flow
Consumers can call the functions unconditionally. With `CONFIG_I2C` enabled, calls resolve to `xe_i2c.c`; otherwise the inline stubs report no device and perform no action.

## Dependencies
The header includes Linux bits, notifier, types, and workqueue definitions, and forward-declares Linux I2C, IRQ, platform, device, fwnode, and Xe types.

## Integration Points
`struct xe_device` owns a pointer to `struct xe_i2c` and global IRQ/PM code uses this API to keep the I2C controller synchronized with device state. The endpoint constants must match the MMIO data read by `xe_i2c.c`.

## Risks
The endpoint address array supports three clients, but the current implementation creates only one AMC client from `addr[1]`. Consumers must not assume all endpoint addresses are instantiated. The stubbed build path silently disables I2C features.

## Test/Build Signals
Builds with `CONFIG_I2C` should compile the full implementation; builds without it should compile callers through stubs. Runtime tests should check `xe_i2c_present()` after probe rather than assuming `xe->info.has_i2c` is sufficient.
