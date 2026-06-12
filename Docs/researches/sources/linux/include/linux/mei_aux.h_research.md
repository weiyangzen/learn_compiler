# Research: sources/linux/include/linux/mei_aux.h

## Purpose
Declares the auxiliary-bus device wrapper used for Intel MEI auxiliary devices. It packages MMIO resources, IRQ, optional extended operation memory, and firmware speed metadata.

## Important APIs/Data Structures
- `struct mei_aux_device` embeds `struct auxiliary_device` and stores IRQ, BAR resource, extended operation memory resource, and `slow_firmware` flag.
- `auxiliary_dev_to_mei_aux_dev()` converts from auxiliary device to MEI wrapper.

## Control Flow
An MEI parent creates an auxiliary device, fills resources and flags, and registers it on the auxiliary bus. Auxiliary drivers recover the MEI-specific wrapper using the conversion macro during probe.

## Dependencies
Includes `linux/auxiliary_bus.h` and uses `struct resource` through that environment.

## Integration Points
Connects Intel MEI core devices with auxiliary drivers, including graphics/security features needing MEI-provided MMIO or extended operation memory.

## Risks
Resource lifetime must be tied to the parent MEI device. `slow_firmware` changes timeout expectations; ignoring it can create false timeout failures. The conversion macro requires the auxiliary device to be embedded exactly as declared.

## Test/Build Signals
Build coverage comes from MEI auxiliary providers and clients. Runtime signals include successful auxiliary probe, correct BAR/IRQ resource use, extended memory handling, and timeout behavior on slow firmware.
