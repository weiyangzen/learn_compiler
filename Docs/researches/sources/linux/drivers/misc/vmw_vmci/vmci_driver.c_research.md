# Research: sources/linux/drivers/misc/vmw_vmci/vmci_driver.c

## Purpose
`vmci_driver.c` is the module-level entry/exit point for the VMCI driver and owns personality initialization policy. It initializes VMCI events, optionally initializes guest and host personalities, exposes current-CID selection, and coordinates the VSOCK transport callback.

## Important APIs/Data Structures
- Module parameters `disable_host` and `disable_guest` control personality initialization.
- `vmci_get_context_id()` returns guest VM CID when guest personality is active, host CID when host personality is active, or invalid when neither is active.
- `vmci_register_vsock_callback()` installs/uninstalls the VSOCK callback and calls it immediately for already-active personalities.
- `vmci_call_vsock_callback()` invokes the registered callback while ensuring the host callback is only delivered once.
- `vmci_drv_init()` and `vmci_drv_exit()` are module init/exit functions.
- `vmci_vsock_mutex` protects callback pointer and host-called state.

## Control Flow
Module init first initializes the event subsystem. It then attempts guest initialization unless disabled and host initialization unless disabled, recording which personalities initialized successfully. If neither initializes, it tears down events and returns `-ENODEV`. Exit reverses initialization by shutting down active guest and host personalities, then exiting events.

CID selection is dynamic: guest activity takes precedence over host activity in `vmci_get_context_id()`. VSOCK registration stores a callback if none is already registered, calls it for active guest code and for existing host users, and resets host-called state on unregister.

## Dependencies
This file depends on VMCI definitions/API, Linux module/init/mutex primitives, and local `vmci_driver.h` and `vmci_event.h`. It calls host and guest personality functions declared in the driver header.

## Integration Points
- `vmci_guest.c` and `vmci_host.c` provide the personality init/exit and active-state APIs.
- `vmci_datagram.c`, `vmci_doorbell.c`, and `vmci_queue_pair.c` use `vmci_get_context_id()` and personality state to resolve routes and handles.
- VSOCK transport code uses exported `vmci_register_vsock_callback()`.

## Risks
- Guest CID takes priority when both personalities are active; callers must understand this unified-driver behavior.
- Partial initialization is allowed: one personality can fail while the other succeeds, so integration code must check active-state APIs.
- VSOCK callback invocation happens under `vmci_vsock_mutex`; callbacks must avoid deadlocking back into registration paths.
- Host callback one-shot tracking means incorrect reset or repeated host user accounting can affect VSOCK activation.

## Test/Build Signals
- Module build should verify init/exit symbol references for both personalities.
- Load tests should cover default, `disable_guest=1`, `disable_host=1`, and both unavailable.
- VSOCK integration tests should verify callback registration before and after personality activation and duplicate registration returning `-EBUSY`.
