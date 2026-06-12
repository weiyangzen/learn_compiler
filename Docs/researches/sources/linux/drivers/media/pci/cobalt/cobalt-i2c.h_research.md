# Research: sources/linux/drivers/media/pci/cobalt/cobalt-i2c.h

## Purpose
Declares Cobalt I2C adapter initialization and teardown functions.

## Important APIs/Data Structures
Exports `int cobalt_i2c_init(struct cobalt *cobalt);` and `void cobalt_i2c_exit(struct cobalt *cobalt);`.

## Control Flow
No executable flow exists in this header. It is used by PCI probe/remove sequencing.

## Dependencies
Assumes `struct cobalt` has been declared by an including header; this file does not include `cobalt-driver.h` itself.

## Integration Points
Connects `cobalt-driver.c` to the I2C implementation that prepares subdevice control buses.

## Risks
No include guard is present. The current contents are only prototypes, so repeated inclusion is low risk, but future additions should add guards.

## Test/Build Signals
Compilation and link resolution of `cobalt_i2c_init`/`cobalt_i2c_exit` from `cobalt-driver.c` validate this interface.
