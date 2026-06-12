# Research: sources/linux/drivers/usb/gadget/config.c

## Purpose
`config.c` provides small shared helpers for building and owning USB descriptor vectors used by gadget configurations and functions. It centralizes descriptor copying, descriptor buffer marshaling, speed descriptor assignment on `usb_function`, descriptor cleanup, and OTG descriptor allocation/initialization.

## Important APIs and Data Structures
- `usb_descriptor_fillbuf()` copies a NULL-terminated array of descriptor pointers into a flat EP0 response buffer and returns the copied byte count.
- `usb_copy_descriptors()` deep-copies a NULL-terminated descriptor vector into one allocation containing both the pointer table and descriptor payloads.
- `usb_assign_descriptors()` copies full-speed, high-speed, SuperSpeed, and SuperSpeedPlus descriptor tables into a `struct usb_function`; SSP falls back to SS if no explicit SSP table is passed.
- `usb_free_all_descriptors()` releases all per-speed descriptor copies in a `usb_function`.
- `usb_otg_descriptor_alloc()` and `usb_otg_descriptor_init()` allocate and initialize USB OTG 1.x or OTG 2.0 descriptors according to `struct usb_gadget::otg_caps`.

## Control Flow
- Descriptor filling starts with caller-provided buffer and length, rejects missing source arrays, then copies each descriptor by its `bLength` until the NULL terminator.
- Descriptor copying first computes total bytes for pointer table plus descriptor bodies, allocates once, then lays out pointers followed by descriptor copies.
- Descriptor assignment tries each requested speed table in order. On any allocation failure it calls `usb_free_all_descriptors()` and returns `-ENOMEM`.
- OTG allocation selects `struct usb_otg20_descriptor` when gadget capabilities report OTG revision 2.0 or newer; otherwise it uses the older OTG descriptor.
- OTG initialization derives HNP/SRP/ADP bits from gadget capabilities, defaults to HNP|SRP when capabilities are absent, then fills either OTG 1.x or OTG 2.0 fields.

## Dependencies
- Uses kernel allocation and module infrastructure plus USB chapter 9, gadget, composite, and OTG headers.
- Depends on `usb_free_descriptors()` from the gadget support API for cleanup.
- Uses `struct usb_gadget::otg_caps` to decide OTG descriptor length and attributes.

## Integration Points
- Function drivers call `usb_assign_descriptors()` during bind and `usb_free_all_descriptors()` during unbind.
- `composite.c` calls `usb_descriptor_fillbuf()` while assembling configuration descriptors for EP0 GET_DESCRIPTOR responses.
- Configfs composite binding uses OTG descriptor helpers when binding a gadget with OTG capabilities.

## Risks
- Source descriptor arrays must be NULL-terminated and valid; this file does not independently validate every descriptor layout beyond `bLength` and destination size.
- `usb_descriptor_fillbuf()` returns `-EINVAL` both for missing source and insufficient buffer, so callers need contextual logging for diagnosis.
- `usb_copy_descriptors()` assumes descriptor `bLength` values are trustworthy; corrupt templates can cause bad copies or malformed output.
- SSP fallback to SS avoids NULL dereferences but may mask missing SuperSpeedPlus-specific tuning.

## Test/Build Signals
- Build coverage appears whenever USB gadget composite/function code is compiled.
- Runtime validation should inspect generated configuration descriptors, verify per-speed descriptor tables remain independent copies, and exercise failure unwinding by injecting allocation failures.
- OTG-specific testing should bind with OTG 1.x and 2.0 capability structures and verify descriptor size, bcdOTG, and HNP/SRP/ADP bits.
