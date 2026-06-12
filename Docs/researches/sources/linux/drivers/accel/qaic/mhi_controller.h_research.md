# Research: sources/linux/drivers/accel/qaic/mhi_controller.h

## Purpose
`mhi_controller.h` declares the QAIC MHI-controller lifecycle API used by the rest of the QAIC driver.

## Important APIs/data structures
- `qaic_mhi_register_controller()` creates and powers up a controller from PCI/BAR/IRQ/family inputs.
- `qaic_mhi_free_controller()` tears the controller down, with a `link_up` flag influencing MHI power-down behavior.
- `qaic_mhi_start_reset()` and `qaic_mhi_reset_done()` split the reset sequence into power-down and repower steps.
- The header relies on `struct mhi_controller` and `struct pci_dev`.

## Control flow
- This is a pure declaration header; it exposes the probe, remove, and reset hooks implemented in `mhi_controller.c`.
- The API shape makes clear that reset handling is two-phase and coordinated externally by the QAIC PCI driver.

## Dependencies
- Uses forward declarations instead of including heavy MHI/PCI headers, keeping the header light for consumers.

## Integration points
- QAIC device core/probe code includes this header to create the MHI transport.
- Reset handling code includes it to delegate transport reset sequencing.

## Risks
- The `family` integer parameter on registration is not type-safe beyond convention; callers must pass one of the `enum aic_families` values from `qaic.h`.
- The `link_up` teardown flag is subtle and requires callers to know the MHI core’s power-down expectations.

## Test/build signals
- Build signal: successful inclusion and linkage prove the QAIC core and MHI transport layer still agree on controller lifecycle signatures.
- Validation should exercise normal probe/remove and reset flows, because those are the only contracts declared here.
