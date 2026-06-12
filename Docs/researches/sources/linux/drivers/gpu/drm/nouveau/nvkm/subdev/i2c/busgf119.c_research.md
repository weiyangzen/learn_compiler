# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busgf119.c

## Purpose
Implements GF119-generation I2C bus drive/sense operations over GF119 GPIO/I2C registers.

## Important APIs/Data Structures
Defines `struct gf119_i2c_bus`, drive/sense helpers for SCL/SDA, an init hook, a bus function table, and `gf119_i2c_bus_new`.

## Control Flow
Construction records the hardware drive index. Init prepares the bus lines/register state. Bit-bang transfers call drive/sense hooks to toggle and sample SCL/SDA.

## Dependencies
Depends on `bus.h` and underlying MMIO register access through the Nouveau device helpers.

## Integration Points
Selected by GF119 and newer pad factories for CCB entries that require bit-banged I2C.

## Risks
Register bit positions must match hardware generation. Incorrect line driving can wedge DDC traffic or fight external pull-ups.

## Test/Build Signals
Runtime signs are functioning DDC reads on GF119-generation outputs and no SCL/SDA timeout errors in bit-bang transfers.
