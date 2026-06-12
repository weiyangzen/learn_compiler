# Research: sources/linux/drivers/staging/vme_user/vme.h

## Purpose
`vme.h` is the public VME framework header for both bridge-independent clients and bridge implementations. It defines VME resource types, address spaces, cycle attributes, data widths, DMA attribute flags, device/driver structures, and prototypes for the exported framework APIs implemented in `vme.c`.

## Important APIs/data structures
Important constants include `VME_A16`, `VME_A24`, `VME_A32`, `VME_A64`, `VME_CRCSR`, user address spaces, maximum address-space sizes, transfer cycle flags, supervisory/user/program/data cycle bits, and data widths `VME_D8` through `VME_D64`. `struct vme_resource` is the generic handle returned to clients and carries a resource type plus a list entry pointer to the bridge-owned resource. `struct vme_dev` wraps a kernel `struct device` with VME bus/slot identity. `struct vme_driver` wraps a kernel `struct device_driver` with VME-specific `match`, `probe`, `remove`, and a bound-device list.

## Control flow
The header encodes the expected call sequence: bridge drivers register bridges, VME client drivers register `struct vme_driver`, probes receive a `struct vme_dev`, clients request resources, configure windows or DMA lists, then free resources on remove. IRQ and LM helpers expose asynchronous callbacks through the same `struct vme_dev`/`struct vme_resource` ownership model.

## Dependencies
The header includes `<linux/bitops.h>` and refers to common kernel types such as `struct device`, `struct device_driver`, `struct list_head`, `dma_addr_t`, `loff_t`, `ssize_t`, and `struct vm_area_desc`, which are supplied by including translation units.

## Integration points
This is the shared contract between `vme.c`, bridge drivers such as `vme_tsi148.c` and `vme_fake.c`, and clients such as `vme_user.c`. `extern const struct bus_type vme_bus_type` allows device drivers to bind to the VME bus. The function prototypes are the bridge-independent API surface consumed by higher-level VME drivers.

## Risks
The flag constants are bitmasks rather than type-safe enums, so invalid combinations can reach runtime validation. `VME_A64_MAX` is represented as `0x10000000000000000ULL`, which exceeds a 64-bit value and is treated specially in `vme_check_window()`. API users must pair each request/allocation with the matching free path; the header cannot enforce resource lifetime or bounds for interrupt vectors.

## Test/build signals
Build success verifies that all users agree on the shared declarations. Runtime signal comes from clients successfully registering with `vme_register_driver()`, requesting resources using these constants, and bridge callbacks accepting the resulting attributes.
