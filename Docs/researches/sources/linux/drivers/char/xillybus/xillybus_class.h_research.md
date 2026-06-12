# Research: sources/linux/drivers/char/xillybus/xillybus_class.h

## Purpose
Declares the shared character-device helper API used by Xillybus and XillyUSB for device-node creation, teardown, and inode resolution.

## Important APIs/Data Structures
- `xillybus_init_chrdev()`: creates the cdev range and user-visible device nodes from discovery data.
- `xillybus_cleanup_chrdev()`: tears down the nodes associated with a given private device pointer.
- `xillybus_find_inode()`: resolves an inode to the owning private pointer and per-device node index.

## Control Flow
There is no runtime flow in the header itself. The declared functions define the lifecycle hooks used during discovery, file open, and device removal in the higher-level Xillybus and XillyUSB drivers.

## Dependencies
- Linux types, `struct device`, VFS inode types, and module/file-operation declarations.
- Implementation in `xillybus_class.c`.

## Integration Points
This header is the narrow ABI between the shared class helper and both driver families. It allows transport-specific code to stay focused on hardware discovery and I/O while delegating `/dev` bookkeeping to one implementation.

## Risks
The API passes raw `private_data` pointers and IDT-derived name blobs, so misuse at the call site can create mismatches that are hard to debug. Prototype drift between this header and `xillybus_class.c` would break two independent driver stacks.

## Test/Build Signals
Primary signals are compile-time: successful inclusion by both Xillybus and XillyUSB, and correct linkage against the exported helper symbols.
