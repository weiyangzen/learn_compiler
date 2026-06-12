# Research: sources/linux/tools/testing/shared/linux/maple_tree.h

## Purpose
Adapts the kernel maple tree API for userspace shared tests.

## Important APIs/Data Structures
Includes `linux/atomic.h`, defines `U8_MAX`, and forwards to `../../../../include/linux/maple_tree.h`.

## Control Flow
Consumers include this shim to get real maple tree declarations while using userspace atomic and allocation compatibility layers.

## Dependencies
Depends on atomic, kernel type, RCU, and allocator shims plus the real maple tree header.

## Integration Points
Pairs with `maple-shim.c` and `maple-shared.h` for maple tree userspace testing.

## Risks
Maple tree internals frequently rely on kernel primitives; missing or oversimplified shims can change behavior.

## Test/Build Signals
Successful maple tree test builds and runs validate the shim.
