# Research: sources/linux/drivers/net/ethernet/sfc/ethtool.c

## Purpose
Defines the primary SFC `ethtool_ops` table and implements SFC-specific handlers for LED identification, register dump, interrupt coalescing, ring sizing, WoL, FEC stats, and timestamp info while delegating many standard operations to common ethtool helpers.

## Important APIs/Data Structures
- `efx_ethtool_ops` is the exported operations table attached to SFC netdevices.
- `efx_ethtool_phys_id()` drives ID LEDs through MCDI.
- `efx_ethtool_get_regs_len()` and `efx_ethtool_get_regs()` expose NIC register dumps.
- Coalescing handlers use `efx_get_irq_moderation()` and `efx_init_irq_moderation()`.
- Ringparam handlers validate sizes and call `efx_realloc_channels()`.
- WoL, FEC, and timestamp handlers dispatch to NIC-type or PTP helpers.

## Control Flow
Ethtool calls enter the function table. Coalescing reads current TX/RX moderation, interprets both standard and legacy IRQ fields, validates shared-channel constraints through `efx_init_irq_moderation()`, then pushes moderation to each channel. Ring changes reject unsupported mini/jumbo rings and oversize queues, enforce RX/TX minimums, and reallocate channels with the new queue sizes. Other operations mainly forward to common helpers or NIC-type callbacks.

## Dependencies
- Kernel ethtool, netdevice, RTNL, and socket timestamp APIs.
- Local common helpers from `ethtool_common.h`, `efx.h`, `efx_channels.h`, RX/TX common code, filters, NIC callbacks, workarounds, and selftest.

## Integration Points
- Registered on the netdev during main driver setup.
- Uses channel reallocation from `efx_channels.c` and IRQ moderation state from `efx.c`.
- Delegates RSS, RXNFC, pause, link settings, module EEPROM, self-test, stats, FEC, and reset operations to shared ethtool helpers and NIC-type callbacks.

## Risks
- Coalescing compatibility accepts both standard and older `*_irq` fields; precedence must remain stable for existing user scripts.
- Ring resize can disrupt active datapath and depends on `efx_realloc_channels()` rollback correctness.
- TX queue minimum is derived from maximum SKB descriptors; too-small values could deadlock the TX path.
- Unsupported ethtool fields must return `-EINVAL` rather than being silently accepted.

## Test/Build Signals
- Build coverage validates the evolving `struct ethtool_ops` members and supported coalesce flags.
- Runtime validation includes `ethtool -c/-C`, `ethtool -g/-G`, register dump, LED identify, WoL get/set, timestamp info, FEC stats, RSS/RXNFC operations, and self-tests.
