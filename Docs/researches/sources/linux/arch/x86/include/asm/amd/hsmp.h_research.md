# Research: sources/linux/arch/x86/include/asm/amd/hsmp.h

## Purpose
This header declares the kernel-side AMD HSMP messaging API and supplies a no-device stub when the HSMP driver is not enabled.

## Important APIs/Data Structures
- `hsmp_send_message(struct hsmp_message *msg)` is the sole API.
- `struct hsmp_message` comes from the UAPI header `<uapi/asm/amd_hsmp.h>`.

## Control Flow
- With `CONFIG_AMD_HSMP`, callers link against a real implementation.
- Without it, the inline stub returns `-ENODEV`.

## Dependencies
- Depends on the public HSMP message definition in the UAPI header.

## Integration Points
- Serves kernel clients that need to send messages to AMD’s host system-management processor.

## Risks
- The stub makes missing driver support compile cleanly but defers failure to runtime.

## Test/Build Signals
- Build success across both config states matters.
- Runtime validation is successful HSMP transactions when the driver is enabled.
