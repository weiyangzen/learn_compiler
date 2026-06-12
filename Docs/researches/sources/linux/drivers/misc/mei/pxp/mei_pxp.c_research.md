# Research: sources/linux/drivers/misc/mei/pxp/mei_pxp.c

## Purpose
`mei_pxp.c` is the MEI client driver that bridges Intel graphics PXP protocol users to ME firmware. It provides send, receive, and GSC scatter-gather command operations through the Linux component framework, allowing i915/Xe-side protected-content code to use the MEI firmware channel.

## Important APIs/data structures
The component API is `struct i915_pxp_component_ops mei_pxp_ops` with `.send`, `.recv`, and `.gsc_command`. `struct i915_pxp_component` is allocated in probe and passed to component clients. The driver matches the PAVP/PXP MEI UUID `MEI_GUID_PXP`. Core helper functions are `mei_pxp_send_message()`, `mei_pxp_receive_message()`, `mei_pxp_gsc_command()`, and `mei_pxp_reenable()`.

## Control flow
Probe enables the MEI client, allocates component state, installs it as driver data, and registers a component master with a typed match against Intel display devices and `I915_COMPONENT_PXP`. Binding sets component ops and `tee_dev`, then calls `component_bind_all()`. Send and receive use `mei_cldev_send_timeout()` and `mei_cldev_recv_timeout()` respectively. For selected transport errors (`-ENOMEM`, `-ENODEV`, `-ETIME`) the channel is disabled and reenabled to recover state. Receive retries once after a short sleep on `-ENOMEM`. Remove deletes the component master, frees state, clears driver data, and disables the MEI client.

## Dependencies
The file depends on MEI client-bus APIs, Linux component framework, PCI helpers, DRM connector and Intel i915 component/PXP TEE headers, and local `mei_pxp.h`.

## Integration points
The component match logic connects MEI PXP to Intel PCI display devices, handling both discrete graphics and PCH-related topologies. GSC command forwarding uses `mei_cldev_send_gsc_command()` with client ID, fence ID, and scatterlists, integrating this client with newer graphics security command paths.

## Risks
The error-recovery strategy resets the MEI client channel after selected failures; callers must tolerate retries and lost in-flight state. Parent-device topology checks can miss valid devices if graphics/MEI hierarchy changes. The receive path’s single retry on allocation failure is conservative but may still fail under sustained memory pressure.

## Test/build signals
Build requires PXP Kconfig dependencies and Intel graphics component headers. Runtime signals include successful probe for the PXP UUID, component binding to i915/Xe, PXP message round trips, GSC command completion, and clean disable on module removal.
