# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-i2c-core.h

## Purpose

`pvrusb2-i2c-core.h` declares the lifecycle boundary for the pvrusb2 I2C adapter. It lets the hardware layer initialize and tear down I2C access without exposing adapter internals to external driver layers.

## Important APIs and Data Structures

The header forward-declares `struct pvr2_hdw` and declares two functions: `pvr2_i2c_core_init(struct pvr2_hdw *)` and `pvr2_i2c_core_done(struct pvr2_hdw *)`.

No public data structures are defined here. The adapter state lives inside `struct pvr2_hdw` in `pvrusb2-hdw-internal.h`.

## Control Flow

The intended flow is one-way lifecycle management. Hardware initialization calls `pvr2_i2c_core_init` after device power-up and before loading V4L2 subdevices. Disconnect and destroy paths call `pvr2_i2c_core_done` to unregister the adapter when it is linked.

## Dependencies

This header has minimal dependencies and only needs the opaque hardware forward declaration. The implementation depends on Linux I2C, module parameters, IR I2C media helpers, FX2 commands, and the private hardware structure.

## Integration Points

`pvrusb2-hdw.c` is the key caller. Its setup path initializes I2C before probing/loading subdevice modules, and its disconnect path tears I2C down before removing USB resources.

## Risks

The small API hides important ordering constraints. I2C initialization assumes FX2 command transport is working and the hardware has been powered up. I2C teardown must occur before USB command buffers and URBs are freed, or later I2C clients can hold stale access paths.

## Test and Build Signals

Build validation is straightforward because this header declares only two functions. Runtime validation is visible when subdevices bind successfully through the adapter and when disconnect removes the adapter without dangling I2C clients or use-after-free warnings.
