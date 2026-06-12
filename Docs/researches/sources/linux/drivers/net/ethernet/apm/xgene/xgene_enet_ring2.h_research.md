# Research: sources/linux/drivers/net/ethernet/apm/xgene/xgene_enet_ring2.h

## Purpose
- This header defines constants for the X-Gene2 ring manager variant and declares the ring2 ops table.
- It separates second-generation ring-state field positions from the ring1 definitions in the generic hardware header.

## Important APIs/Data Structures
- Defines `X2_NUM_RING_CONFIG`, interrupt mailbox size/register bits, and field positions for address mode, interrupt line, CRID, threshold, ring type, dequeue interrupt enable, recombination timeout, and queue message count.
- Exports `struct xgene_ring_ops xgene_ring2_ops`.

## Control Flow
- No executable flow; `xgene_enet_ring2.c` uses these constants when its ops callbacks are selected by main setup.
- The ring2 ops table becomes active for second-generation hardware based on `pdata->enet_id`.

## Dependencies
- Includes `xgene_enet_main.h` for `struct xgene_ring_ops` and shared private state.
- Depends on Linux bit macros via the broader include context.

## Integration Points
- Included by `xgene_enet_main.h` so main setup can reference `xgene_ring2_ops`.
- Provides the constant contract between ring2 implementation and the shared ring allocation/datapath code.

## Risks
- Incorrect X2 field definitions affect ring setup, interrupt mapping, and queue length reporting.
- The header is small but included through the central main header, so declaration drift affects every original driver object.

## Test/Build Signals
- Build signal is successful selection and linking of `xgene_ring2_ops`.
- Runtime signal is functioning X-Gene2 ring interrupts and queue processing.
