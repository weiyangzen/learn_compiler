# Research: sources/linux/drivers/crypto/ccp/platform-access.h

## Purpose
Defines the PSP platform-access subdevice state and publishes its lifecycle hooks. It exists to isolate platform-access transport details from the broader PSP core while still sharing common PSP state.

## Important APIs/Data Structures
- `struct psp_platform_access_device` stores the owning `dev`/`psp`, parsed `platform_access_vdata`, mailbox and doorbell mutexes, and an opaque `platform_access_data` pointer.
- Declares `platform_access_dev_init()` and `platform_access_dev_destroy()`.

## Control Flow
- The header itself is declarative, but the data structure explains that mailbox and doorbell paths are intentionally serialized independently, which is reflected in `platform-access.c`.

## Dependencies
- Includes the PSP platform-access UAPI header and `psp-dev.h`.
- Depends on `struct platform_access_vdata` coming from the SP hardware-description layer in `sp-dev.h`.

## Integration Points
- `psp_device.platform_access_data` is expected to point at this structure.
- Included by both the transport implementation and callers that need the init/destroy hooks.

## Risks
- The `void *platform_access_data` field suggests future extension or unused legacy plumbing; it is currently non-descriptive and could become a source of ambiguity if repurposed.
- Any register-layout mismatch in `platform_access_vdata` will not be caught here and only surfaces at runtime.

## Test/Build Signals
- Struct field typing ties together `psp-dev.c`, `sp-dev.h`, and `platform-access.c`; interface drift would fail the build quickly.
- Separate mutexes are a design signal that tests should consider concurrent mailbox and doorbell callers.
