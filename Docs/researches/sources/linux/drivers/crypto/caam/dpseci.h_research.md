# Research: sources/linux/drivers/crypto/caam/dpseci.h

## Purpose
This header defines the public software API and data model for DPSECI objects. It describes queue layout, destination configuration, SEC capability reporting, and congestion-notification configuration for DPAA2 CAAM integrations.

## Important APIs/Data Structures
- Core control prototypes: `dpseci_open/close/enable/disable/reset/is_enabled`.
- Object attribute structs: `struct dpseci_cfg`, `struct dpseci_attr`, `struct dpseci_sec_attr`.
- Queue configuration/attribute structs: `struct dpseci_dest_cfg`, `struct dpseci_rx_queue_cfg`, `struct dpseci_rx_queue_attr`, `struct dpseci_tx_queue_attr`.
- Congestion types and config: `enum dpseci_congestion_unit`, `struct dpseci_congestion_notification_cfg`.
- Constants such as `DPSECI_MAX_QUEUE_NUM`, `DPSECI_ALL_QUEUES`, `DPSECI_OPT_HAS_CG`, and queue-option masks.

## Control Flow
The header contains no runtime logic. It establishes the types and flags consumed by `dpseci.c` and its callers when preparing or decoding MC commands.

## Dependencies
- Forward declaration of `struct fsl_mc_io`; no heavy includes required in the header.

## Integration Points
- Shared contract between DPAA2 CAAM management code and the MC wrapper implementation.
- Values map directly to `dpseci_cmd.h` payload fields and MC firmware semantics.

## Risks
- Struct fields encode firmware-facing semantics, so accidental layout or meaning drift can break compatibility.
- Some flags are context-sensitive, especially queue and congestion-notification options.

## Test/Build Signals
- Successful compilation of both callers and `dpseci.c` depends on this header.
- Runtime behavior is indirectly validated through MC command success and correct queue/SEC configuration.
