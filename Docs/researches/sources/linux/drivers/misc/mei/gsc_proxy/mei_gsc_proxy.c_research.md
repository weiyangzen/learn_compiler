# Research: sources/linux/drivers/misc/mei/gsc_proxy/mei_gsc_proxy.c

## Purpose
This MEI client driver proxies messages between Intel graphics GSC proxy users and ME firmware.

## Important APIs/Data Structures
It registers `mei_gsc_proxy_driver` for UUID `0f73db04-97ab-4125-b893-e904ad0d5464`. `mei_gsc_proxy_ops` implements the DRM/i915 GSC proxy component operations with MEI send and receive wrappers. `struct i915_gsc_proxy_component` is allocated as component master data.

## Control Flow
Probe enables the MEI client, allocates component data, adds a typed component match for built-in Intel VGA devices on bus 0 with subcomponent `I915_COMPONENT_GSC_PROXY`, stores driver data, and registers a component master. Bind fills the ops and MEI device pointer then binds all matching components. Send/recv call `mei_cldev_send()` and `mei_cldev_recv()`. Remove deletes the component master, frees data, clears drvdata, and disables the MEI client.

## Dependencies
It depends on the MEI client bus, Linux component framework, PCI device matching, DRM connector/i915 component headers, and the i915 GSC proxy MEI interface.

## Integration Points
It binds above MEI firmware enumeration and below Intel graphics component users. It intentionally rejects discrete graphics by requiring PCI bus number 0.

## Risks
Component matching is narrow and platform-specific. Probe error paths must disable the MEI client after partial component setup. Send/receive are synchronous wrappers and inherit MEI connection state failures.

## Test/Build Signals
Runtime success is a bound component between the MEI GSC proxy client and an Intel built-in VGA device. Errors appear as MEI enable, component master add, send, receive, or disable warnings.
