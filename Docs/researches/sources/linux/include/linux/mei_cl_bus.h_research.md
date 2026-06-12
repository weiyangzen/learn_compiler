# Research: sources/linux/include/linux/mei_cl_bus.h

## Purpose
Declares the Intel MEI client bus API. It lets MEI client drivers bind to firmware-exposed ME clients, exchange messages, receive async callbacks, manage vtags, DMA buffers, and register as Linux device drivers.

## Important APIs/Data Structures
- `struct mei_cl_device` represents a MEI client device with bus linkage, Linux device, ME host/client handles, name, RX/notification work and callbacks, matching state, and private data.
- `struct mei_cl_driver` wraps a driver with ID table, probe, and remove callbacks.
- Registration macros/functions include `mei_cldev_driver_register()`, `mei_cldev_driver_unregister()`, and `module_mei_cl_driver()`.
- I/O APIs include send/receive with optional timeout and vtag variants, callback registration, UUID/version/MTU queries, enable/disable, GSC command submission, and DMA map/unmap.

## Control Flow
Drivers register an MEI client driver, probe matched `mei_cl_device` objects, enable the client, send or receive buffers synchronously or with timeout, and optionally install RX/notification callbacks that run via work items. Remove disables the client and releases mapped DMA.

## Dependencies
Includes device, UUID, and module device-table headers; forward-declares MEI internals and scatterlists.

## Integration Points
Connects firmware ME clients to kernel drivers such as security, graphics, or platform services. The bus abstracts ME transport details while exposing MEI-specific UUID, MTU, vtag, and GSC command concepts.

## Risks
Clients must honor MTU and timeout behavior. Callback registration and work scheduling require correct lifetime handling during remove. DMA mappings are per-client resources and must be unmapped. Vtag variants require both sides to agree on tag semantics.

## Test/Build Signals
Build coverage comes from MEI client drivers. Runtime validation should cover probe/remove, enable/disable, send/receive timeouts, RX and notification callbacks, UUID/version/MTU queries, vtag I/O, GSC scatterlist commands, and DMA map/unmap cleanup.
