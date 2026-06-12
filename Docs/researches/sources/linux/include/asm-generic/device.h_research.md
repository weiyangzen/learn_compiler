# Research: sources/linux/include/asm-generic/device.h

## Purpose
Declares empty generic architecture device-data structures used by the driver core when an architecture has no private fields.

## Important APIs/Data Structures
- Data declarations: struct `dev_archdata`, struct `pdev_archdata`.

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: None visible in this header.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through architecture include wrappers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- The main risk is treating this fallback as universally correct: many asm-generic headers are defaults that an architecture may need to override for correctness or performance.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
