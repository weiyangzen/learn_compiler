# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_rss.h

## Purpose
`hclge_comm_rss.h` declares the shared RSS constants, firmware command payload structures, RSS shadow configuration structure, tuple bit definitions, and helper prototypes used by HNS3 PF/VF RSS implementations.

## Important APIs/data structures
- `struct hclge_comm_rss_cfg` stores the cached 40-byte RSS key, indirection table pointer, selected algorithm, tuple configuration, and RSS queue size.
- `struct hclge_comm_rss_tuple_cfg` holds per-flow tuple masks for IPv4/IPv6 TCP, UDP, SCTP, and fragment flows.
- `struct hclge_comm_rss_config_cmd` is the firmware RSS generic config payload for hash algorithm and key chunks.
- `struct hclge_comm_rss_ind_tbl_cmd` represents one chunk of the RSS indirection table, including packed high queue-ID bits and low queue-ID bytes.
- `struct hclge_comm_rss_tc_mode_cmd` carries packed per-TC RSS mode values.
- Constants define firmware RSS algorithms, key size, table chunk size, tuple bit positions, set bitmap, hash key chunk size, and TC mode bit fields.
- Prototypes expose initialization, readback, conversion, and programming helpers implemented in `hclge_comm_rss.c`.

## Control flow
The header establishes the data flow for RSS callers. Driver code keeps a `hclge_comm_rss_cfg` instance, initializes it with `hclge_comm_rss_init_cfg()`, programs key/table/tuple/TC settings through the setter helpers, and serves ethtool readback from the getter/conversion helpers. Firmware command descriptors use the command payload structs declared here.

## Dependencies
The header includes Linux types, `hnae3.h`, and `hclge_comm_cmd.h`. It depends on ethtool flow/hash field definitions through function prototypes and on command queue structures such as `struct hclge_comm_hw`.

## Integration points
- `hclge_comm_rss.c` is the implementation companion and uses every major structure in this header.
- AE operations in `hnae3_ae_ops` can expose RSS support to ethtool by calling these helpers.
- Firmware opcode and descriptor submission dependencies are inherited from `hclge_comm_cmd.h`.
- Device specs in `hnae3_ae_dev` supply table size and key size assumptions consumed by helpers.

## Risks
- Structure layouts are firmware-facing; changing sizes, field order, or reserved bytes can break command compatibility.
- Constants such as `HCLGE_COMM_RSS_KEY_SIZE` and `HCLGE_COMM_RSS_CFG_TBL_SIZE` must match firmware and device specs.
- Tuple bit definitions mix ethtool semantics and firmware semantics; incorrect conversion can cause packets to distribute differently than requested.

## Test/build signals
- Build signals include successful compilation of common RSS implementation and any PF/VF wrappers that include this header.
- Runtime validation comes from ethtool RSS get/set commands and traffic distribution across queues.
- Protocol-level changes need hardware or firmware-backed tests because normal compilation cannot validate descriptor payload correctness.
