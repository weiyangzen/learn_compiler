# Research: sources/linux/include/linux/lockdep_api.h

## Purpose
Provides a thin include wrapper for the lockdep public API.

## Important APIs/Data Structures
This header defines no local APIs or structures. It includes `<linux/lockdep.h>`, re-exporting lockdep declarations and macros.

## Control Flow
No local control flow exists. All behavior is inherited from `lockdep.h`.

## Dependencies
The sole dependency is `linux/lockdep.h`.

## Integration Points
Code can include this API wrapper when it wants the lockdep interface without depending on the exact underlying header name.

## Risks
Because it is just a wrapper, any semantic or configuration changes in `lockdep.h` propagate directly. There is no independent abstraction boundary here.

## Test/Build Signals
Successful inclusion and compilation of `lockdep.h` through this wrapper is the only direct build signal.
