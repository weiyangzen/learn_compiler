# Research: sources/linux/drivers/s390/cio/cio_inject.h

## Purpose
Declares the optional CIO CRW injection interface used to substitute artificial CRWs for hardware-provided channel reports during tests.

## Important APIs/Data Structures
When `CONFIG_CIO_INJECT` is enabled, it declares the static key `cio_inject_enabled` and `stcrw_get_injected(struct crw *crw)`.

## Control Flow
No control flow exists in the disabled case. In enabled builds, CRW collection can test the static key and call `stcrw_get_injected()` to retrieve a pending injected CRW before or instead of hardware `stcrw()` behavior.

## Dependencies
Depends on `CONFIG_CIO_INJECT` and `<asm/crw.h>` for `struct crw`. It also relies on the implementation in `cio_inject.c`.

## Integration Points
Used by the low-level CRW retrieval path in the CIO stack and by `cio_inject.c` itself. The static key lets production paths avoid injection overhead when disabled.

## Risks
Callers must guard injection-specific references with `CONFIG_CIO_INJECT`. Because the header hides everything in disabled builds, unconditional use outside the config block would fail to compile.

## Test/Build Signals
Compile both with and without `CONFIG_CIO_INJECT`. Runtime test signals in enabled builds are successful static-key gating and correct one-shot retrieval of injected CRW data.
