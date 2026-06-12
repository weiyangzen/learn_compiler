# Research: sources/linux/arch/s390/boot/version.c

## Purpose
This file materializes the human-readable kernel_version string used by early boot diagnostics. It packages generated build metadata into a single constant that the decompressor can print before the full kernel is running.

## Important APIs/Data Structures
Its only exported symbol is kernel_version, assembled from UTS_RELEASE, compile user and host, and UTS_VERSION from generated headers. There are no functions or mutable data structures.

## Control Flow
There is no runtime control flow; the compiler emits a constant string. The runtime effect is simply that other early-boot files can reference kernel_version in panic and OOM output.

## Dependencies
It depends on generated build headers under include/generated and on boot.h for the extern contract. The correctness of the string therefore tracks the normal kernel build metadata pipeline.

## Integration Points
physmem_info.c and pgm_check.c print kernel_version in fatal paths, making this file part of the earliest diagnostics path. It also seeds the parmarea default kernel_version pointer via ipl_parm.c.

## Risks
This file is low risk, but stale generated headers or unusual build metadata can affect the contents of early diagnostics. Because it is used before userspace exists, readability of the assembled string matters operationally.

## Test/Build Signals
The main signal is that early boot panic paths print the expected kernel release and build provenance. Compile success against generated headers is the immediate build signal.
