# Research: sources/gcc/libgomp/config/accel/thread-stacksize.h

## Purpose
This header defines the default OpenMP worker stack size policy for accelerator targets where host-style thread stacks are not meaningful.

## Important APIs/Data Structures
The only exported item is `#define GOMP_DEFAULT_STACKSIZE 0`.

## Control Flow
There is no executable logic. The macro is consumed by generic startup code that chooses a default stack size when none is specified by the user.

## Dependencies
It depends only on the generic runtime honoring `GOMP_DEFAULT_STACKSIZE`.

## Integration Points
This header overrides host defaults for accelerator builds such as NVPTX, where conventional pthread stacks do not apply.

## Risks
A zero default is correct only if the surrounding target runtime truly ignores or replaces host stack allocation. Reusing this header on a target with real software-managed worker stacks would be unsafe.

## Test/Build Signals
The main signal is successful build-time selection of a target-appropriate stack-size default without host stack-allocation code attempting to reserve memory.
