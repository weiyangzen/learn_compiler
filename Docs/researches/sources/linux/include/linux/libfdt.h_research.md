# Research: sources/linux/include/linux/libfdt.h

## Purpose
`libfdt.h` provides the kernel include wrapper for the flattened device tree library. It supplies the Linux environment header before including the shared DTC libfdt implementation header.

## Important APIs/Data Structures
This file defines no local APIs. Its exported surface is whatever `../../scripts/dtc/libfdt/libfdt.h` provides, adapted through `linux/libfdt_env.h`.

## Control Flow
There is no executable logic. Include order is the core behavior: Linux-specific type and endian definitions are established first, then the upstream/shared libfdt header is included.

## Dependencies
It depends on `linux/libfdt_env.h` and the relative scripts-tree libfdt header.

## Integration Points
Kernel code that manipulates flattened device trees includes this wrapper rather than the raw scripts header so type and endian conversion macros match Linux kernel conventions.

## Risks
The relative include path couples the kernel wrapper to the scripts/dtc tree layout. Any mismatch between `libfdt_env.h` and the expectations of the imported libfdt header can break parsing or endian conversion.

## Test/Build Signals
Build signals are kernel configurations that parse or modify FDT blobs. Runtime signals include boot-time DT parsing, overlay or reserved-memory handling where applicable, and libfdt selftests if available in the tree.
