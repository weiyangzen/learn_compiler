# Research: sources/linux/drivers/video/fbdev/matrox/matroxfb_maven.h

## Purpose

`matroxfb_maven.h` provides the private adapter structure used by Matrox Maven TV-out support. It bridges the Matrox framebuffer state with Linux's bit-banged I2C infrastructure.

## Important APIs/Data Structures

`struct i2c_bit_adapter` contains an `i2c_adapter`, initialization flag, `i2c_algo_bit_data`, a `struct matrox_fb_info *minfo` back-pointer, and data/clock bit masks for the Matrox GPIO-style I2C lines.

## Control Flow

The header has no executable flow. It defines the shape expected by both the Matrox I2C adapter setup code and `matroxfb_maven.c`, which recovers the enclosing adapter with `container_of()`.

## Dependencies

It includes Linux ioctl, I2C, and `i2c-algo-bit` headers plus `matroxfb_base.h`. Those dependencies make the structure usable in both low-level Matrox adapter code and the Maven I2C client.

## Integration Points

The main integration point is `container_of(clnt->adapter, struct i2c_bit_adapter, adapter)` in the Maven client initialization path. The `minfo` member lets the I2C-discovered Maven encoder attach itself back to the correct framebuffer head.

## Risks

Because the Maven client assumes this exact wrapper around `struct i2c_adapter`, using a different adapter implementation would break the `container_of()` relationship. The mask fields are hardware-specific and must match the Matrox GPIO wiring used by the adapter implementation.

## Test/Build Signals

Build signals are successful compilation with I2C bit-algorithm support and Matrox framebuffer structures. Runtime signal is Maven probe finding the owning `matrox_fb_info` through this wrapper and attaching the secondary output without crashes.
