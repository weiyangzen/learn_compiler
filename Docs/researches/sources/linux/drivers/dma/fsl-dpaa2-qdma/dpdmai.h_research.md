# Research: sources/linux/drivers/dma/fsl-dpaa2-qdma/dpdmai.h

## Purpose
This header defines the Management Complex command IDs, queue configuration types, version expectations, and public helper prototypes for the DPDMAI object used by the DPAA2 qDMA driver.

## Important APIs/Data Structures
- Version constants `DPDMAI_VER_MAJOR` and `DPDMAI_VER_MINOR` define the interface version the driver expects.
- Command ID macros such as `DPDMAI_CMDID_OPEN`, `DPDMAI_CMDID_GET_ATTR`, `DPDMAI_CMDID_SET_RX_QUEUE`, and `DPDMAI_CMDID_GET_TX_QUEUE` describe the MC protocol surface.
- `struct dpdmai_cfg`, `struct dpdmai_attr`, `struct dpdmai_dest_cfg`, `struct dpdmai_rx_queue_cfg`, `struct dpdmai_rx_queue_attr`, and `struct dpdmai_tx_queue_attr` are the externally visible control/attribute structures for queue configuration and discovery.
- `enum dpdmai_dest` encodes how an RX queue is delivered: parked, DPIO-notified, or DPCON-routed.
- Function prototypes such as `dpdmai_open()`, `dpdmai_close()`, `dpdmai_get_attributes()`, `dpdmai_set_rx_queue()`, `dpdmai_get_rx_queue()`, and `dpdmai_get_tx_queue()` are the main API consumed by `dpaa2-qdma.c`.

## Control Flow
This header underpins a standard MC-object flow:
1. Open the object and obtain a token.
2. Query object attributes, including version and queue counts.
3. Discover request/response FQIDs from TX/RX queue attributes.
4. Bind RX queues to DPIO destinations by setting `struct dpdmai_rx_queue_cfg`.
5. Enable, reset, disable, or destroy the object as needed.

## Dependencies
- Depends on Linux integer types and the Management Complex command transport definitions used by the implementation.
- The user of this header must supply an `fsl_mc_io` portal and understand token-based MC command lifetimes.

## Integration Points
- Consumed directly by `dpaa2-qdma.c` for queue discovery and DPIO binding.
- Implemented by `dpdmai.c`, which marshals these structures into MC command payloads.
- Represents the boundary between DMAEngine-facing qDMA logic and DPAA2 Management Complex control-plane logic.

## Risks
- Version constants are policy-sensitive; if firmware advances incompatibly, probe will fail even if only minor semantics changed.
- Queue-count and priority assumptions are encoded in fixed constants like `DPDMAI_MAX_QUEUE_NUM` and `DPDMAI_PRIO_NUM`.
- Since this is a protocol header, field interpretation must stay in lockstep with MC firmware expectations.

## Test/Build Signals
- Build success requires all prototypes and struct layouts to remain compatible with `dpdmai.c` and `dpaa2-qdma.c`.
- Runtime signals include successful attribute reads, valid FQID discovery, and successful RX-queue binding to DPIO destinations.
