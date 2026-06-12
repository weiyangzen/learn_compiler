# Research: sources/linux/arch/s390/include/uapi/asm/unistd.h

## Purpose
This header is the s390 UAPI entry point for syscall numbers.

## Important APIs/data structures
Its only exported content is the inclusion of `<asm/unistd_64.h>`, which carries the actual syscall-number definitions for this architecture/configuration path.

## Control flow
There is no logic in this wrapper. Inclusion flows directly into the 64-bit syscall table definitions.

## Dependencies
The file depends entirely on `<asm/unistd_64.h>`.

## Integration points
It is the include path used by kernel UAPI consumers, libc, audit code, tracing tools, and any code that needs the s390 syscall-number namespace.

## Risks
The main risk is interpretive: this wrapper looks trivial, but it anchors the architecture’s syscall numbering contract. Any change to the included target file would have wide effects even though this wrapper itself is small.

## Test/build signals
There are no tests here. Successful inclusion and correct syscall-number matches across userland tooling are the practical signals.
