# Research: sources/gcc/libgomp/config/linux/doacross.h

## Purpose
This header provides the Linux-specific spin-wait primitive used by doacross synchronization.

## Important APIs/Data Structures
The sole API is `doacross_spin(unsigned long *addr, unsigned long expected, unsigned long cur)`.

## Control Flow
The helper loops indefinitely, calling `cpu_relax`, reloading the watched value with relaxed atomics, and returning once the value exceeds the expected sequence number.

## Dependencies
It depends on `libgomp.h`, `errno.h`, and `wait.h` for `cpu_relax`.

## Integration Points
Generic doacross scheduling code includes this header when targeting Linux.

## Risks
The comment notes missing backoff logic, so long waits can waste CPU. Progress also depends entirely on another thread eventually incrementing the watched slot.

## Test/Build Signals
Signals include correct release once the dependency counter advances and successful compilation under hidden-visibility settings.
