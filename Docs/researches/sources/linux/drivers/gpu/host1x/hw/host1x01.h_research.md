# Research: sources/linux/drivers/gpu/host1x/hw/host1x01.h

## Purpose
Declares the host1x01 initialization entry point used by the platform match table.

## Important APIs/data structures
Forward-declares `struct host1x` and prototypes `host1x01_init()`.

## Control flow
The header is included by `dev.c`; after OF matching selects this generation, probe calls the init function to install operation tables.

## Dependencies
Depends only on the opaque `struct host1x` declaration, keeping the generation API narrow.

## Integration points
Connects the top-level `dev.c` SoC descriptor to `hw/host1x01.c`.

## Risks
Prototype drift between this header and the implementation would break SoC initialization at compile time.

## Test/build signals
Compile-time inclusion by `dev.c` is the main signal; runtime signal is the init hook being called for the matching compatible.
