# Research: sources/linux/drivers/comedi/drivers/ni_labpc.c

## Purpose
This file is the ISA-specific front-end for NI Lab-PC boards. It chooses per-board capabilities, reserves ISA resources, delegates most functionality to the shared Lab-PC core, and optionally enables ISA DMA support.

## Important APIs/data structures
- `labpc_boards[]` describes Lab-PC-1200, Lab-PC-1200AI, and Lab-PC+ capabilities via `struct labpc_boardinfo`.
- `labpc_attach()` is the ISA attach path.
- `labpc_detach()` unwinds ISA DMA and shared Lab-PC state.

## Control flow
- `labpc_attach()` reserves the ISA I/O region, calls `labpc_common_attach()` to build the actual subdevices and interrupt behavior, and then calls `labpc_init_dma_chan()` if an IRQ was successfully acquired.
- `labpc_detach()` frees any DMA channel, detaches the common Lab-PC layer, and performs legacy Comedi detach cleanup.

## Dependencies
- Directly depends on the shared interfaces declared in `ni_labpc.h`.
- Optionally depends on ISA DMA helper APIs from `ni_labpc_isadma.h`.
- Leaves almost all device semantics to `ni_labpc_common.c`.

## Integration points
- Registered as legacy driver `ni_labpc`.
- Passes user-selected IRQ and DMA channel values into the shared/common and ISA-DMA layers.
- Board feature bits such as `has_ao` and `is_labpc1200` are consumed later by `labpc_common_attach()`.

## Risks
- This wrapper assumes `labpc_common_attach()` establishes enough state for DMA setup; changes in attach ordering could break that assumption.
- DMA is only initialized when `dev->irq` is set, coupling DMA use to interrupt availability.

## Test/build signals
- Build signal: small legacy module plus explicit board-name table.
- Runtime signal: attach success depends on I/O-region reservation and shared attach completing.
- No direct tests exist here; functionality is mostly a proxy for whether the common and ISA-DMA layers initialize correctly.
