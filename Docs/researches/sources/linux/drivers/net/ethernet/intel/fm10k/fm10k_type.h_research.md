# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_type.h

## Purpose
Core FM10K hardware contract. This header defines device IDs, error codes, register offsets and bit masks, descriptor formats, bus/statistics/state structures, PF/VF operation tables, SR-IOV state, and the central `struct fm10k_hw` used throughout the FM10K driver.

## Important APIs/Data Structures
- Hardware constants cover PCIe capabilities, MSI-X/SR-IOV, PF/VF registers, queue control, DMA, DGLORT, RSS/RETA, VLAN tables, interrupt moderation, statistics, faults, and descriptor requirements.
- Bus and stats structures include `fm10k_bus_info`, `fm10k_hw_stat`, `fm10k_hw_stats_q`, and `fm10k_hw_stats`.
- Operation tables `struct fm10k_mac_ops`, `struct fm10k_iov_ops`, and descriptor `struct fm10k_info` define how PF/VF implementations plug into common code.
- Runtime state includes `struct fm10k_mac_info`, `struct fm10k_iov_info`, `struct fm10k_vf_info`, `struct fm10k_swapi_info`, and `struct fm10k_hw`.
- Packet ring ABI is described by `struct fm10k_tx_desc`, `struct fm10k_tx_desc_cache`, `union fm10k_rx_desc`, RSS/cast enums, status/error bits, and `struct fm10k_ftag`.

## Control Flow
- This header has no executable flow, but it shapes driver control flow through operation-table callbacks for reset/init/start/stop, host state, VLAN and MAC updates, xcast mode, lport state, DGLORT mapping, stats, DMA mask, faults, and SR-IOV resource operations.
- Register macros are used by PF/VF code to drive queue setup, reset sequencing, interrupt moderation, mailbox memory, and stats reads.
- The `fm10k_info` selection determines whether PF or VF operation tables are installed into `struct fm10k_hw`.

## Dependencies
- Includes Linux fixed-width types, byte-order helpers, Ethernet helpers, and `fm10k_mbx.h`.
- Exposes `struct fm10k_mbx_info` inside `struct fm10k_hw` and as the first field of `struct fm10k_vf_info`, which is required by PF-side VF mailbox handler casting.

## Integration Points
- Included by FM10K PF, VF, TLV, mailbox, common, PCI, netdev, ethtool, and statistics code.
- Provides the shared ABI between descriptor-processing code and hardware DMA rings.
- Provides constants for mailbox protocols that encode VLAN clear/override bits, DGLORT maps, xcast modes, and VF traffic-control limits.

## Risks
- Register offsets and bit masks are hardware ABI; changes can silently break device programming.
- `struct fm10k_vf_info` layout is constrained because `mbx` must remain first for casts in PF handlers.
- Descriptor and TLV-facing structures depend on exact endian and alignment semantics.
- Several macros reuse fields for software signaling, such as ITR scale encoded in `TDLEN`; callers must preserve those conventions during reset/init paths.
- Stats array size is `FM10K_MAX_QUEUES_PF`, while hardware can expose more total queues, so code must choose the correct PF/VF stats container.

## Test/Build Signals
- Compile signals are broad because most FM10K translation units depend on this header for register names and structures.
- Runtime signals include successful PF/VF initialization, correct queue ownership, sane descriptor DMA operation, valid stats deltas, and correct interrupt moderation.
- Failure signals often surface as FM10K-specific error constants such as `FM10K_ERR_PARAM`, `FM10K_ERR_NO_RESOURCES`, `FM10K_ERR_DMA_PENDING`, and `FM10K_ERR_RESET_FAILED`.
