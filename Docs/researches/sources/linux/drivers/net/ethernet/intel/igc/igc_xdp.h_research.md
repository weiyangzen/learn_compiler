# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_xdp.h

## Purpose
This header declares the igc XDP setup functions and provides a small helper to test whether an adapter currently has an XDP program attached.

## Important APIs/Data Structures
- `igc_xdp_set_prog(struct igc_adapter *adapter, struct bpf_prog *prog, struct netlink_ext_ack *extack)` attaches or removes the adapter-level XDP program.
- `igc_xdp_setup_pool(struct igc_adapter *adapter, struct xsk_buff_pool *pool, u16 queue_id)` enables or disables an AF_XDP pool for one queue.
- `igc_xdp_is_enabled()` returns `!!adapter->xdp_prog`.

## Control Flow
The only control flow in this header is the inline `igc_xdp_is_enabled()` predicate. It intentionally treats XDP as enabled based on adapter program presence, not AF_XDP pool state or per-ring flags.

## Dependencies
The declarations require `struct igc_adapter`, `struct bpf_prog`, `struct netlink_ext_ack`, and `struct xsk_buff_pool` to be visible from including files. The implementation is in `igc_xdp.c`.

## Integration Points
Netdev XDP handlers include this header to call program and pool setup functions. Other igc code can use `igc_xdp_is_enabled()` when deciding whether ring resets or AF_XDP state changes must quiesce queue processing.

## Risks
Because `igc_xdp_is_enabled()` only checks `adapter->xdp_prog`, code that needs to know whether zero-copy pools are active must inspect ring or pool state separately. The header does not provide stubs for builds without XDP, so the surrounding driver build must satisfy the XDP dependencies.

## Test/Build Signals
Build signals are missing XDP type declarations. Runtime validation is indirect through `igc_xdp.c`: XDP attach/detach should change the predicate, and AF_XDP pool changes should not be mistaken for program attachment.
