# Research: sources/linux/include/asm-generic/current.h

## Purpose
Defines the generic `current` task lookup through `current_thread_info()->task` for architectures that store task state in thread info. The file is intentionally small, acting as a stable include point rather than a feature implementation.

## Important APIs/Data Structures
- Macros and aliases: `get_current()`, `current`.

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation.

## Dependencies
- Includes: `<linux/thread_info.h>`.
- Configuration symbols: None visible in this header.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through macro aliases consumed by generic kernel headers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- The main risk is treating this fallback as universally correct: many asm-generic headers are defaults that an architecture may need to override for correctness or performance.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
