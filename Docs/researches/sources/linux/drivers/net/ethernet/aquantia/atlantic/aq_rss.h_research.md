# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_rss.h

## Purpose
`aq_rss.h` defines the data container used to configure Receive Side Scaling for Atlantic hardware: base CPU, indirection table sizing, hash key sizing, secret key, and indirection table.

## Important APIs/Data Structures
- `struct aq_rss_parameters` contains `base_cpu_number`, `indirection_table_size`, `hash_secret_key_size`, `hash_secret_key[]`, and `indirection_table[]`.
- The array sizes come from `AQ_CFG_RSS_HASHKEY_SIZE` and `AQ_CFG_RSS_INDIRECTION_TABLE_MAX`.

## Control Flow
The header has no executable control flow. `aq_nic_rss_init()` populates this structure with a static key and queue distribution, while A0/B0 hardware implementations consume it in `hw_*_rss_set()` and `hw_*_rss_hash_set()`.

## Dependencies
It includes `aq_common.h` and `aq_cfg.h` for type definitions and RSS sizing constants.

## Integration Points
`struct aq_nic_cfg_s` embeds `aq_rss_parameters`. Hardware ops program the RSS redirection table and secret key from it. Vector allocation uses `base_cpu_number` to derive IRQ affinity CPU indices.

## Risks
- The hardware implementations pack indirection table entries into 3-bit fields; `num_rss_queues` and table values must fit hardware limits.
- The static hash key is copied as raw bytes into a u32 array; endianness handling is performed later by hardware-specific `__swab32()`.

## Test/Build Signals
Runtime signals include even RX distribution over RSS queues, correct IRQ affinity base CPU use, and hardware RSS key/table programming without polling timeouts.
