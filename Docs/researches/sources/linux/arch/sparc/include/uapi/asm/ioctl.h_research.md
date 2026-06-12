# Research: sources/linux/arch/sparc/include/uapi/asm/ioctl.h

## Purpose
Defines the SPARC ioctl number encoding and decoding scheme.

## Important APIs/Data Structures
- Bit-field constants `_IOC_*BITS`, masks, shifts, and direction values `_IOC_NONE/_IOC_READ/_IOC_WRITE` define the ABI layout.
- Constructors `_IO`, `_IOR`, `_IOW`, and `_IOWR` generate command numbers.
- Decoders `_IOC_DIR`, `_IOC_TYPE`, `_IOC_NR`, `_IOC_SIZE` plus compatibility helpers `IOC_IN`, `IOC_OUT`, `IOC_INOUT`, `IOCSIZE_MASK`, and `IOCSIZE_SHIFT` decode existing numbers.

## Control Flow
The header maps ioctl commands into a packed integer with SPARC-specific overlapping DIR/SIZE semantics. Drivers and user code use the constructors to create commands and the decoders to inspect incoming numbers.

## Dependencies
Self-contained macro header.

## Integration Points
Foundational dependency for all SPARC UAPI headers that declare ioctls, including APC, environment control, framebuffer, tty, watchdog, and openprom interfaces in this file set.

## Risks
This is core ABI machinery. The overlapping DIR/SIZE layout is intentionally nontrivial for binary compatibility, so edits can break every ioctl interface on the architecture.

## Test/Build Signals
Build signal is successful compilation of all SPARC ioctl-using headers and drivers. Runtime validation is cross-checked indirectly through working ioctl interfaces.
