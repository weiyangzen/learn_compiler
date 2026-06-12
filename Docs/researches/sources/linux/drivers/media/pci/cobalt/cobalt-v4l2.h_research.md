# Research: sources/linux/drivers/media/pci/cobalt/cobalt-v4l2.h

## Purpose
Declares Cobalt V4L2/ALSA node registration and teardown functions.

## Important APIs/Data Structures
Exports `int cobalt_nodes_register(struct cobalt *cobalt);` and `void cobalt_nodes_unregister(struct cobalt *cobalt);`.

## Control Flow
No runtime flow exists in the header. The implementation iterates streams to register/unregister video devices or ALSA devices.

## Dependencies
Assumes `struct cobalt` is visible from the including context.

## Integration Points
Used by `cobalt-driver.c` in PCI probe/remove after subdevices and stream metadata have been initialized.

## Risks
No include guard is present. The prototype-only content is safe today but fragile if expanded.

## Test/Build Signals
Successful compilation of `cobalt-driver.c` and link against `cobalt-v4l2.o` validate the interface.
