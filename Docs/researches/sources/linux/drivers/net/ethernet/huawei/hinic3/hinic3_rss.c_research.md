# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_rss.c

## Purpose
This file implements Receive Side Scaling setup for HINIC3 net devices. It chooses queue count, allocates RSS key/indirection resources, initializes default hash types, programs hardware RSS tables and hash engine through firmware interfaces, enables/disables RSS, and releases RSS configuration memory.

## Important APIs and Data Structures
Public APIs are `hinic3_rss_init`, `hinic3_rss_uninit`, `hinic3_clear_rss_config`, and `hinic3_try_to_enable_rss`. Important payloads are `l2nic_cmd_cfg_rss`, `l2nic_cmd_rss_set_indir_tbl`, `l2nic_cmd_rss_ctx_tbl`, `l2nic_cmd_cfg_rss_engine`, and `l2nic_cmd_cfg_rss_hash_key`, all defined outside this file. The driver-side state lives in `hinic3_nic_dev` fields such as `rss_hkey`, `rss_indir`, `rss_hash_type`, `rss_type`, `max_qps`, `q_params.num_qps`, and flags.

## Control Flow
`hinic3_try_to_enable_rss` reads maximum queue count, checks feature support, allocates key and indirection arrays, sets the RSS flag, chooses queue count from default RSS CPUs capped by hardware maximum, initializes RSS type bits, and programs hardware parameters with RSS disabled. `hinic3_rss_init` later enables RSS by calling the same hardware parameter path with `rss_en = 1`. Hardware programming sets the hash key, fills a default indirection table with `ethtool_rxfh_indir_default`, sends the indirection table through command queue direct response, sends RSS type/hash engine through management mailbox, and finally sends the RSS enable/queue-count command. `hinic3_rss_uninit` disables RSS; `hinic3_clear_rss_config` frees memory.

## Dependencies
The file depends on Linux ethtool RSS helpers, HINIC3 command queue helpers, mailbox messaging, hardware interface helpers, NIC config definitions, and netdev private state. It uses `netdev_rss_key_fill`, `netif_get_num_default_rss_queues`, and `hinic3_test_support`.

## Integration Points
Queue count chosen here drives TX/RX queue-pair allocation elsewhere. The RSS flag controls whether the netdev uses multiple queues. Ettool operations can build on the stored key and indirection arrays, though this file only initializes defaults.

## Risks
Failure in preprogramming RSS parameters falls back to one queue and clears resources, but `q_params.num_qps` is set to `max_qps` after `max_qps` may be forced to one. Firmware status handling maps many failures to `-EINVAL` or `-EIO`, reducing diagnostic precision. Unsupported RSS context type is returned as a management status value and will abort setup unless callers explicitly treat it as acceptable.

## Test/Build Signals
Build signals include availability of L2NIC RSS command structures and mailbox helpers. Runtime signals include successful hash key, indirection, context, engine, and RSS enable commands; correct queue spreading under RX load; clean single-queue fallback when RSS is unsupported; and successful disable during close/unload.
