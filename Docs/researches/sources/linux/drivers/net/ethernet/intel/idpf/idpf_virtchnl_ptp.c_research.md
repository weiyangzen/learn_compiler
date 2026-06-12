# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_virtchnl_ptp.c

## Purpose
`idpf_virtchnl_ptp.c` implements PTP and hardware timestamp Virtchnl2 messages for IDPF. It negotiates PTP capability and register-offset data, performs mailbox-based get/set/adjust clock operations, obtains per-vport TX timestamp latch capabilities, requests TX timestamp latch values asynchronously, and completes timestamped SKBs.

## Important APIs/data structures
- `idpf_ptp_get_caps()` exchanges `virtchnl2_ptp_get_caps`, stores capability bits, base increment value, maximum adjustment, secondary mailbox peer information, and direct-access register addresses when supported.
- Clock operations use `virtchnl2_ptp_get_dev_clk_time`, `virtchnl2_ptp_get_cross_time`, `virtchnl2_ptp_set_dev_clk_time`, `virtchnl2_ptp_adj_dev_clk_time`, and `virtchnl2_ptp_adj_dev_clk_fine`.
- `idpf_ptp_get_vport_tstamps_caps()` builds `struct idpf_ptp_vport_tx_tstamp_caps`, free/in-use latch lists, latch status array, and latch metadata from `virtchnl2_ptp_get_vport_tx_tstamp_caps`.
- `idpf_ptp_get_tx_tstamp()` sends an async `VIRTCHNL2_OP_PTP_GET_VPORT_TX_TSTAMP` request and uses `idpf_ptp_get_tx_tstamp_async_handler()` to process replies.

## Control flow
PTP setup begins with `idpf_ptp_get_caps()`, which requests a capability bitmap and then derives feature access modes through `idpf_ptp_get_features_access()`. For direct-access features, returned register offsets are translated through `idpf_get_reg_addr()` into adapter PTP register pointers. For mailbox-access features, the later clock operations send typed Virtchnl2 messages through `idpf_vc_xn_exec()` and require exact-size replies.

Per-vport TX timestamping starts with `idpf_ptp_get_vport_tstamps_caps()`. It validates that adapter PTP exists and that both TX timestamp and device clock access are available, requests latch capabilities, validates the variable-length reply size, initializes free/in-use lists and status locks, and stores each latch index and optional direct register offsets. Timestamp retrieval moves eligible in-use latch trackers from `IDPF_PTP_REQUEST` to `IDPF_PTP_READ_VALUE`, sends the latch indexes asynchronously, and later the async handler matches returned valid latch indexes, extends timestamps to 64-bit time, calls `skb_tstamp_tx()`, consumes the SKB, returns the latch to the free list, and updates vport timestamp stats.

## Dependencies
The file depends on `idpf.h` for adapter/vport state, `idpf_ptp.h` for PTP state structures and timestamp extension helpers, `idpf_virtchnl.h` for transaction execution and async callback type, and `virtchnl2.h` for PTP wire structs and opcodes. It also uses kernel list, spinlock, SKB timestamp, endian conversion, and stats synchronization APIs.

## Integration points
`idpf_vc_core_init()` invokes PTP initialization after base capability and PTYPE setup, and `idpf_vport_init()` calls `idpf_ptp_get_vport_tstamps_caps()` for uplink vports. The main virtchnl sender can route selected PTP opcodes through a secondary mailbox when `idpf_ptp_get_caps()` marks that peer path valid. TX datapath timestamp code uses the latch capability state populated here, while XDP metadata timestamp support relies on PTP time extension helpers and cached PHC time maintained by the PTP subsystem.

## Risks
The file mixes direct-register and mailbox access modes; incorrect capability interpretation can leave register pointers unset or send unsupported mailbox messages. Variable-length latch capability and latch-value replies must exactly match `struct_size()` expectations. Async timestamp completion is list and state-machine sensitive: stale SKBs, invalid latch indexes, or status transitions that fail leave timestamps unreported. The async request allocates a buffer only for the send path and must not rely on caller stack lifetime after `idpf_vc_xn_exec()` returns.

## Test/build signals
Build signals require `CONFIG_PTP_1588_CLOCK` coverage and matching PTP structs from `virtchnl2.h` and `idpf_ptp.h`. Runtime signals include successful PTP capability negotiation, correct direct register mapping where advertised, exact-size replies for clock operations, per-vport latch capability allocation, async TX timestamp replies updating SKB hardware timestamps, and graceful `-EOPNOTSUPP` when PTP or required access modes are unavailable.
