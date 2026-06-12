# Research: sources/linux/drivers/char/ipmi/ipmi_plat_data.c

## Purpose
This file builds synthetic IPMI platform devices from normalized `ipmi_plat_data` input. It translates a compact description of either a system-interface transport or SSIF transport into a `platform_device` with resources and software-node properties that downstream IPMI platform drivers can probe.

## Important APIs and Data Structures
- `struct ipmi_plat_data`: caller-supplied description containing interface kind, SI type, address space, base address, register geometry, IRQ, slave address, and address source.
- `ipmi_platform_add()`: the only exported API; allocates a `platform_device`, derives resources/properties, attaches them, and registers the device.
- Local arrays `struct resource r[4]` and `struct property_entry pr[6]`: temporary encoded view of address windows, IRQ, and typed device properties such as `ipmi-type`, `i2c-addr`, `slave-addr`, `addr-source`, `reg-shift`, and `reg-size`.

## Control Flow
- `ipmi_platform_add()` inspects `p->iftype`.
- For `IPMI_PLAT_IF_SI`, it chooses resource span count from the SI type: BT gets three address resources, other valid SI types get two, and invalid types get none.
- Default register sizing is normalized if `regsize` or `regspacing` are zero.
- For `IPMI_PLAT_IF_SSIF`, no MMIO/PIO resources are created; instead the I2C address property is emitted.
- The function allocates a platform device, optionally constructs address resources in IO or MEM space, appends an IRQ resource if present, attaches resources, attaches a managed software node with the collected properties, and finally registers the platform device.
- On any failure after allocation, it logs through the device context and drops the reference with `platform_device_put()`.

## Dependencies
- Linux platform bus APIs from `<linux/platform_device.h>`.
- Property/software node support through `device_create_managed_software_node()`.
- IPMI constants from `ipmi_plat_data.h` and SI defaults from `ipmi_si.h`.

## Integration Points
- Hardcoded and hotmod discovery code call `ipmi_platform_add()` to materialize ad hoc interfaces as probeable platform devices.
- The created devices are expected to match IPMI platform drivers by name, such as `"hardcode-ipmi-si"` or `"hotmod-ipmi-si"`, carrying enough properties/resources for `ipmi_si` or SSIF platform glue to continue initialization.

## Risks
- Resource layout assumptions are encoded here. Wrong `regspacing`, `regsize`, or BT resource count would shift downstream register interpretation without further validation.
- Invalid SI types fall through to “no resources” mode, which is safe from a crash perspective but may create a registered device that cannot probe meaningfully.
- Property sizing is fixed to small on-stack arrays, so future expansion must keep bounds in sync with worst-case emitted entries.

## Test/Build Signals
- Build signal: the file exports `ipmi_platform_add`, indicating it is reusable glue rather than a standalone module.
- Runtime success is visible through the absence of `Unable to add hard-code resources/properties/device` errors and the successful probe of whichever platform driver owns the chosen device name.
- Good tests would validate SI BT/KCS resource shapes, SSIF property-only creation, optional IRQ propagation, and cleanup on intermediate registration failure.
