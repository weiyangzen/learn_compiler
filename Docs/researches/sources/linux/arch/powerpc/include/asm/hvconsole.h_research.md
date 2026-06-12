# Research: sources/linux/arch/powerpc/include/asm/hvconsole.h

## Purpose
Declares the PowerPC LPAR hypervisor console character I/O interface. It exposes the narrow VTERM send/receive contract used by the HVC VIO console layer.

## Important APIs/Data Structures
- `MAX_VIO_PUT_CHARS` and `SIZE_VIO_GET_CHARS` codify the firmware transfer granularity.
- `hvc_get_chars()` and `hvc_put_chars()` are the runtime data-path functions.
- `hvc_vio_init_early()` initializes early console support.

## Control Flow
- Console code asks the hypervisor-backed implementation to fetch or emit at most the firmware-supported chunk size.
- Early boot paths can initialize HVC VIO before the full console stack is online.

## Dependencies
- Depends on HVC/VIO console code and firmware hcalls implemented elsewhere.
- Uses kernel-only character-buffer types.

## Integration Points
- The generic HVC framework and PPC64 VIO console support use these entry points.
- `hvsi.h` can also sit nearby conceptually, but this header targets the simple VTERM path rather than the HVSI packet protocol.

## Risks
- Firmware-imposed chunk limits mean callers must handle partial transfers correctly.
- Early console code runs in fragile boot contexts where missing init ordering is hard to recover from.

## Test/Build Signals
- Build coverage comes from PPC64 console configurations.
- Runtime testing requires early boot console output and bidirectional HVC VIO character transfer.
