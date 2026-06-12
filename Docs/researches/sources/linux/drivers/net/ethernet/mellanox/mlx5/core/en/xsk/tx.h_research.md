# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/tx.h

## Purpose

This header declares the mlx5e AF_XDP TX entry points. It provides the small interface needed by netdev wakeup code and XDP SQ polling code without exposing TX implementation details.

## Important APIs/Data Structures

- `mlx5e_xsk_wakeup` accepts a netdevice, queue id, and wakeup flags and triggers TX polling for AF_XDP.
- `mlx5e_xsk_tx` transmits XSK descriptors from an `mlx5e_xdpsq` within a caller-supplied budget and reports whether more work remains.

## Control Flow

The wakeup function is called from the netdevice AF_XDP wakeup operation, while `mlx5e_xsk_tx` is called by the channel polling path for a configured XSK SQ. The header does not define policy; it exposes the hooks implemented in `tx.c`.

## Dependencies

The header depends on `en.h` for mlx5e netdevice and XDP SQ types. The implementation additionally requires XSK driver APIs and XDP transmit helpers, but those are intentionally hidden from consumers of this header.

## Integration Points

Consumers are mlx5e channel poll and netdev operation code that need to wake or drain AF_XDP TX. It is paired with `setup.h` because TX only exists for channels where an XSK SQ has been opened.

## Risks

The budgeted TX return semantics must match the caller's NAPI scheduling expectations; a mismatch can leave XSK TX stalled or cause unnecessary polling. The header offers no compile-time guard that the SQ is XSK-backed, so callers must use the channel state correctly.

## Test/Build Signals

Successful build confirms the AF_XDP TX hooks are visible to mlx5e. Runtime signals include wakeup-driven TX progress and correct budget behavior under sustained AF_XDP send load.
