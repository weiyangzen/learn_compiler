# Research: sources/linux/drivers/scsi/elx/efct/efct_unsol.h

## Purpose

`efct_unsol.h` is the small public interface for unsolicited frame handling. It exposes the receive callback used by hardware RQ processing and the FCP/ABTS dispatch helpers used within the EFCT target path.

## Important APIs/Data Structures

- `efct_unsolicited_cb(void *arg, struct efc_hw_sequence *seq)`: top-level receive callback for unsolicited sequences.
- `efct_dispatch_fcp_cmd(struct efct_node *node, struct efc_hw_sequence *seq)`: dispatch a parsed FCP command sequence for a known target node.
- `efct_node_recv_abts_frame(struct efct_node *node, struct efc_hw_sequence *seq)`: dispatch an ABTS/BLS sequence for a known target node.

## Control Flow

The header describes the boundary between RQ completion and target frame parsing. `efct_hw_rqpair_process_rq()` provides an `efc_hw_sequence` and calls `efct_unsolicited_cb()`. The implementation then routes frames either to FCP command handling, ABTS handling, or discovery fallback. The two lower-level functions are exposed for direct node-specific dispatch if another path has already resolved the node.

## Dependencies

The prototypes depend on `struct efc_hw_sequence` from the EFC/HW receive path and `struct efct_node` from LIO target session state. The header itself has only include guards and no direct includes, so including files must already have the relevant type declarations.

## Integration Points

- Included by `efct_hw.c`, `efct_hw_queues.c`, `efct_unsol.c`, and `efct_xport.c`.
- Implemented in `efct_unsol.c`.
- Called by RQ-pair processing in `efct_hw_queues.c`.

## Risks

- The header does not forward-declare the structs it uses; include order must provide those types.
- The callback returns `int`, but ownership of `seq` is determined by implementation behavior, not visible in the prototype.
- Any future unsolicited-frame mode beyond RQ pair needs compatible sequence semantics.

## Test/Build Signals

Build should confirm all includers see `struct efc_hw_sequence` and `struct efct_node`. Runtime validation comes from successful unsolicited FCP command dispatch, ABTS handling, and RQ sequence recycling.
