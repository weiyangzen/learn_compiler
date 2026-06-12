# Research: sources/linux/drivers/s390/crypto/zcrypt_cex4.h

## Purpose
This header declares the lifecycle interface for the CEX4-through-CEX8 zcrypt AP driver.

## Important APIs/Data Structures
It declares `zcrypt_cex4_init()` and `zcrypt_cex4_exit()`. No structures, constants, or operation tables are exposed through the header.

## Control Flow
The header has no runtime logic. The declared init function registers AP card and queue drivers; the declared exit function unregisters them in the implementation.

## Dependencies
The header has no includes. Callers only need compatible declarations for the init and exit symbols.

## Integration Points
This file is the narrow include point for module-level code that starts or stops the CEX4-family driver.

## Risks
Because the API is intentionally small, any consumer needing card or queue internals must use other zcrypt APIs rather than this header. Signature drift between the header and implementation would be caught at compile time.

## Test/Build Signals
Successful build verifies that the implementation provides the declared functions. Runtime signals come from AP driver registration performed by `zcrypt_cex4_init()`.
