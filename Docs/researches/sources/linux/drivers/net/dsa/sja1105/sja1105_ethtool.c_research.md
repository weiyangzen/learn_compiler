# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_ethtool.c

## Purpose

This file implements ethtool statistics support for SJA1105/SJA1110 switch ports. It defines the readable hardware counter catalogue, reads counter fields over SPI, and exposes the counter names and counts through DSA ethtool callbacks.

## Important APIs/Data Structures

- `enum sja1105_counter_index` assigns stable indices for MAC, HL1, HL2, and P/Q/R/S-only ETHER counters.
- `struct sja1105_port_counter` describes each counter field: statistics area, ethtool name, register word offset, bit range, and whether the field is 64-bit.
- `sja1105_port_counters[]` is the central counter metadata table.
- `sja1105_get_ethtool_stats()`, `sja1105_get_strings()`, and `sja1105_get_sset_count()` are exported to the DSA switch ops from `sja1105_main.c`.

## Control Flow

- The DSA ethtool stats path asks for the count, strings, then values.
- Each public function chooses the maximum supported counter index based on whether the chip is first-generation E/T or later P/Q/R/S/SJA1110.
- `sja1105_port_counter_read()` computes the per-port hardware address from `priv->info->regs->stats[area][port]`, reads either four or eight bytes via SPI, and unpacks the configured bit field into a `u64`.
- Empty-name table slots are skipped so enum gaps and family boundaries do not become user-visible stats.

## Dependencies

- Includes `sja1105.h` for `struct sja1105_private`, register descriptors, SPI transfer helpers, chip IDs, and `enum sja1105_stats_area`.
- Uses `sja1105_xfer_buf()` and `sja1105_unpack()` for hardware access and field extraction.
- Integrates with kernel ethtool string conventions through `ETH_GSTRING_LEN`, `ETH_SS_STATS`, and `ethtool_puts()`.

## Integration Points

- `sja1105_main.c` wires these functions into `struct dsa_switch_ops` as `.get_ethtool_stats`, `.get_strings`, and `.get_sset_count`.
- `sja1105_spi.c` provides the per-chip `regs->stats` base addresses used by the counter reader.
- User space observes these counters through `ethtool -S` on DSA user ports.

## Risks

- Counter metadata must stay aligned with hardware manuals; wrong offsets or bit ranges silently produce misleading statistics.
- The first-generation counter cutoff omits ETHER counters that are not available on E/T, so chip identification must be correct.
- Stats collection stops after the first SPI read error, leaving later values unfilled for that request.
- Some counters share 32-bit words; field definitions must not overlap incorrectly or duplicate names in a way that confuses ethtool output.

## Test/Build Signals

- Build signal: all `enum sja1105_stats_area` values referenced by counters must have matching register arrays in chip descriptors.
- Runtime signal: `ethtool -S <port>` should list the same number of names reported by `sja1105_get_sset_count()` and should avoid SPI read errors in kernel logs.
- Family signal: E/T devices expose counters through `__MAX_SJA1105ET_PORT_COUNTER`, while newer devices additionally expose ETHER counters up to `__MAX_SJA1105PQRS_PORT_COUNTER`.
