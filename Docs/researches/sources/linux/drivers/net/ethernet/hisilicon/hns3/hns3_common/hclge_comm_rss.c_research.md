# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_rss.c

## Purpose
`hclge_comm_rss.c` implements shared Receive Side Scaling configuration helpers for HNS3 PF/VF code. It initializes RSS keys and indirection tables, converts ethtool RSS hash function/tuple requests into firmware command payloads, programs RSS key, tuple, indirection, and traffic-class modes, and exposes cached RSS state back to ethtool callers.

## Important APIs/data structures
- `hclge_comm_rss_init_cfg()` allocates the RSS indirection table, selects default hash algorithm, initializes tuple masks and key material, and builds the default indirection table.
- `hclge_comm_set_rss_hash_key()` validates ethtool hash function selection, sends the algorithm/key to firmware, and updates shadow state.
- `hclge_comm_set_rss_indir_table()` writes the firmware indirection table in chunks of `HCLGE_COMM_RSS_CFG_TBL_SIZE`.
- `hclge_comm_set_rss_tuple()` validates requested hash fields, builds an input tuple command, sends it, and updates cached tuple state.
- `hclge_comm_set_rss_tc_mode()` packs per-TC offset, valid, and size fields into firmware RSS TC mode descriptors.
- `hclge_comm_get_rss_hash_info()`, `hclge_comm_get_rss_indir_tbl()`, `hclge_comm_get_rss_tuple()`, and `hclge_comm_convert_rss_tuple()` expose shadow state in ethtool-compatible form.
- The static `hclge_comm_hash_key[]` is the default 40-byte RSS key.

## Control flow
Initial setup calls `hclge_comm_rss_init_cfg()`, which sets VF RSS size from `nic->kinfo.rss_size` when the handle is VF-capable, chooses Toeplitz for older devices and simple hash for V2+, initializes default tuple bits, allocates an indirection table with `devm_kcalloc()`, copies the default key, and fills queue IDs modulo `rss_size`.

RSS key programming uses `hclge_comm_parse_rss_hfunc()` to map ethtool hash modes to firmware algorithm IDs. `hclge_comm_set_rss_algo_key()` then sends one or more `HCLGE_OPC_RSS_GENERIC_CONFIG` commands, each carrying up to 16 key bytes plus algorithm and key offset metadata.

Tuple programming starts from the cached tuple set, computes requested source/destination IP and L4 port bits, applies flow-type-specific updates, rejects unsupported fields or IPv6 SCTP ports on older devices, sends `HCLGE_OPC_RSS_INPUT_TUPLE`, and mirrors accepted values into `rss_cfg`.

Indirection programming divides `ae_dev->dev_specs.rss_ind_tbl_size` by 16, fills low queue-ID bytes plus packed high bits, and sends one `HCLGE_OPC_RSS_INDIR_TABLE` command per chunk.

## Dependencies
The file includes `linux/skbuff.h`, `hnae3.h`, `hclge_comm_cmd.h`, and `hclge_comm_rss.h`. It depends on ethtool hash constants (`ETH_RSS_HASH_*`, `RXH_*`, flow type constants), kernel math helpers (`roundup_pow_of_two`, `ilog2`), device-managed allocation, endian helpers, and the common command queue API.

## Integration points
- AE operations for `get_rss_key_size`, `get_rss`, `set_rss`, `get_rss_tuple`, and `set_rss_tuple` can wrap these common helpers.
- Firmware interaction is entirely through `hclge_comm_cmd_send()` using RSS opcodes from `hclge_comm_cmd.h`.
- Device version and specs from `hnae3_ae_dev` influence default algorithm, tuple support, key/table sizing, and TC mapping.
- Cached `hclge_comm_rss_cfg` state is the source for ethtool readback and for subsequent partial updates.

## Risks
- `hclge_comm_rss_indir_init_cfg()` divides by `rss_cfg->rss_size`; callers must ensure RSS size is nonzero before initialization.
- Indirection programming assumes table size is an exact multiple of `HCLGE_COMM_RSS_CFG_TBL_SIZE`; unexpected firmware specs could leave entries unprogrammed.
- `hclge_comm_set_rss_indir_table()` reuses a descriptor but calls setup each loop; high-bit packing relies on zeroed descriptor state from setup.
- Device-version restrictions for IPv6 SCTP port hashing must remain aligned with firmware behavior.
- Shadow state only updates after successful firmware commands; callers should not bypass helpers if they expect ethtool readback to stay consistent.

## Test/build signals
- Compile signals come from common RSS helpers and ethtool-facing PF/VF wrappers building against these prototypes.
- Runtime signals include successful `ethtool -x`, `ethtool -X`, and RSS tuple operations, plus absence of "failed to configure RSS key/table/input/tuple" logs.
- Edge cases worth testing include no-change hash function, user-provided key, invalid hash fields, IPv6 SCTP on V2-or-older devices, and multi-TC RSS mode programming.
