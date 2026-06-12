# Research: sources/linux/tools/arch/powerpc/include/uapi/asm/errno.h

## Purpose
This UAPI header mostly imports generic Linux errno values for PowerPC but overrides `EDEADLOCK` to the PowerPC ABI value.

## Important APIs/Data Structures
- Undefines `EDEADLOCK`, includes `<asm-generic/errno.h>`, then undefines and redefines `EDEADLOCK` as `58`.

## Control Flow
There is no runtime flow. The only sequence-sensitive behavior is preprocessing order around the generic include and override.

## Dependencies
It depends on `<asm-generic/errno.h>`.

## Integration Points
PowerPC UAPI consumers, syscall decoding, and trace/perf tools include this for architecture-correct error numbers.

## Risks
The double undef/define pattern is intentional. Removing the override would silently use the generic value and break ABI compatibility for `EDEADLOCK`.

## Test/Build Signals
Successful PowerPC UAPI builds and checks that `EDEADLOCK == 58` are the main signals.
