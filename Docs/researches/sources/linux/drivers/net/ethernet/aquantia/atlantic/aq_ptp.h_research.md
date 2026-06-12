# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_ptp.h

## Purpose
`aq_ptp.h` declares the Atlantic PTP integration API and supplies no-op or unsupported stubs when PTP clock support is not built. It also defines the special ring indices used for PTP traffic and hardware timestamp completions.

## Important APIs/Data Structures
- `PTP_8TC_RING_IDX`, `PTP_4TC_RING_IDX`, and `PTP_HWST_RING_IDX` reserve hardware ring indices for PTP traffic and timestamp completion.
- `aq_ptp_ring_idx()` chooses PTP ring index based on `enum aq_tc_mode`.
- Public functions cover PTP init/free/register, IRQ lifecycle, ring lifecycle, service work, timestamp offset updates, clock initialization, TX/RX timestamp handling, hwtstamp config, ring identification, link-change handling, ring counts, and stats.
- Stub implementations return success/no-op values or `-EOPNOTSUPP` for TX when `CONFIG_PTP_1588_CLOCK` is not reachable.

## Control Flow
In PTP-enabled builds, functions are implemented in `aq_ptp.c`. In disabled builds, inline stubs keep the NIC and ring code buildable without conditional logic around every PTP call. `aq_ptp_ring_idx()` is always available and maps 8-TC mode to ring 8, otherwise ring 16.

## Dependencies
It includes Linux hardware timestamp config declarations via `linux/net_tstamp.h` and local `aq_ring.h` for ring and traffic-class types.

## Integration Points
`aq_nic.c` uses the full lifecycle and link-change API. `aq_ring.c` uses ring identification and timestamp extraction/cleanup hooks. Ethtool/netdev timestamp configuration code outside this subset can use hwtstamp get/set and PTP clock access.

## Risks
- The PTP ring index is fixed by traffic-class mode; future ring layout changes must keep these reserved indices valid.
- Stub behavior means callers may see success even when PTP is not actually available, except for TX returning `-EOPNOTSUPP`.
- Comments note that PTP availability must be checked before config operations; unchecked `aq_ptp_s *` use can still be unsafe outside stubbed wrappers.

## Test/Build Signals
Builds with and without `CONFIG_PTP_1588_CLOCK` should both compile. Runtime signals in enabled builds include correct reservation of PTP rings and one or two PTP RX ring stats depending on hardware timestamp support.
