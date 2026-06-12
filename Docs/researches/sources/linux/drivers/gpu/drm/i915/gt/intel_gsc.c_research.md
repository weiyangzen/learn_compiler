# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gsc.c

## Purpose
`intel_gsc.c` initializes and tears down i915 Graphics Security Controller interfaces as MEI auxiliary devices. It describes platform-specific HECI resources, allocates optional extended operational memory in LMEM, wires per-interface IRQ descriptors, registers HuC notifiers for HECI1, and routes GT interrupt bits to generic IRQ handling.

## Important APIs/data structures
Public functions are `intel_gsc_init()`, `intel_gsc_fini()`, and `intel_gsc_irq_handler()`. Local `struct gsc_def` describes each interface's auxiliary device name, BAR offset, BAR size, polling mode, slow firmware flag, and LMEM size. `gsc_def_dg1[]` and `gsc_def_dg2[]` provide platform definitions for HECI1 and HECI2. `gsc_ext_om_alloc()` and `gsc_ext_om_destroy()` manage contiguous LMEM GEM objects for extended operational memory.

## Control flow
`intel_gsc_init()` exits if the platform lacks HECI GSC, otherwise initializes each interface. `gsc_init_one()` skips remote tiles, skips HECI1 if PXP HECI is unavailable, chooses DG1/DG2 definitions, allocates an IRQ descriptor unless polling is requested, allocates and pins LMEM when required, fills a `mei_aux_device` resource/IRQ descriptor, initializes the auxiliary device, optionally registers a HuC notifier, and adds the device. Failure unwinds through `gsc_destroy_one()`. IRQ handling checks `GSC_IRQ_INTF(0/1)` bits and forwards valid interface IRQs through `generic_handle_irq_safe()`. `intel_gsc_fini()` destroys both interfaces.

## Dependencies
The file depends on Linux IRQ and auxiliary bus APIs, MEI auxiliary devices, PCI resources, i915 platform macros, GEM LMEM object creation/pinning, GT logging, HuC notifier registration, and GSC register definitions.

## Integration points
It bridges i915 GT ownership of GSC MMIO/interrupt resources to MEI drivers via auxiliary devices. HECI1 can notify HuC code, and GSC IRQ bits from the GT interrupt handler are demultiplexed to Linux IRQ descriptors.

## Risks
Only the first tile initializes GSC on multi-tile setups. Unsupported platform definitions produce warnings and no device. IRQ descriptors and auxiliary devices require careful unwind ordering, especially because auxiliary device release frees the MEI object. LMEM allocation/pinning failure disables that interface.

## Test/build signals
Runtime signals include auxiliary `mei-gsc`/`mei-gscfi` device creation, correct BAR resources, IRQ descriptor allocation, HuC notifier registration for HECI1, successful LMEM allocation on DG2 HECI1, and clean teardown. Build signals cover MEI auxiliary, IRQ, and GEM LMEM API compatibility.
