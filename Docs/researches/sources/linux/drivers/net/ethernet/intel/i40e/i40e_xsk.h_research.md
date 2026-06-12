# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_xsk.h

## Purpose
This header declares the i40e AF_XDP zero-copy interface used by the rest of the driver. It keeps XSK setup, RX refill/clean, TX clean, wakeup, and ring cleanup entry points available without exposing implementation details.

## Important APIs/Data Structures
- `PKTS_PER_BATCH` defines the TX batching width used by the implementation's unrolled descriptor fill path.
- Forward declarations cover `i40e_ring`, `i40e_vsi`, `net_device`, and `xsk_buff_pool`.
- Declared APIs include queue-pair enable/disable, XSK pool setup, zero-copy RX buffer allocation and cleaning, XDP TX completion cleaning, XSK wakeup, RX buffer-info reallocation, and zero-copy RX buffer-info clearing.

## Control Flow
- This header has no executable flow, but its prototypes separate the call paths: queue setup attaches/detaches pools, RX paths call refill/clean helpers, TX/NAPI paths call completion helpers, and netdev wakeup calls `i40e_xsk_wakeup`.

## Dependencies
- Includes Linux scalar types and relies on i40e core type definitions supplied by including translation units.
- Its declarations are implemented by `i40e_xsk.c` and consumed by i40e queue setup, NAPI, and netdev operation code.

## Integration Points
- Provides the boundary between i40e core TX/RX code and AF_XDP-specific code.
- Exposes `i40e_queue_pair_disable` and `i40e_queue_pair_enable` as dependencies that the XSK implementation uses during live pool attach/detach.

## Risks
- Prototype drift between this header and call sites will break builds across i40e modules.
- `PKTS_PER_BATCH` must remain consistent with implementation assumptions in the batched TX descriptor code.
- Callers must only use zero-copy RX APIs on rings whose software buffer storage has been reallocated for XSK.

## Test/Build Signals
- Compile coverage comes from any i40e build with `i40e_xsk.c`.
- Runtime checks are AF_XDP pool setup, XDP RX/TX traffic, wakeup handling, and queue cleanup during interface down or pool detach.
