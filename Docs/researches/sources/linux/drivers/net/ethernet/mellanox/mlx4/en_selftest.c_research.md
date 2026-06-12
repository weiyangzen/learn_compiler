# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/en_selftest.c

## Purpose
`en_selftest.c` implements ethtool self-tests for the mlx4 Ethernet driver. It checks hardware health/register access, loopback transmit/receive, interrupts, link status, and supported link speed, then reports results through the ethtool self-test buffer.

## Important APIs/data structures
The exported function is `mlx4_en_ex_selftest()`. Local helpers are `mlx4_en_test_registers()`, `mlx4_en_test_loopback_xmit()`, `mlx4_en_test_loopback()`, `mlx4_en_test_interrupts()`, `mlx4_en_test_link()`, and `mlx4_en_test_speed()`. The code uses `struct mlx4_en_priv`, `struct net_device`, `struct sk_buff`, `struct ethhdr`, `priv->validate_loopback`, `priv->loopback_ok`, `priv->port_state`, `MLX4_EN_NUM_SELF_TEST`, and loopback payload/retry constants.

## Control flow
`mlx4_en_ex_selftest()` clears the result buffer. For offline tests, it records carrier state, turns carrier off, waits for TX queues to drain, and if unicast loopback is supported runs the register health check and loopback test when the port is up and MTU is large enough. It restores carrier if it was previously up. It then always runs interrupt, link, and speed tests, and marks `ETH_TEST_FL_FAILED` if any buffer entry is nonzero. The loopback test enables validation mode, updates loopback state, transmits a deterministic ARP-framed payload, polls for `priv->loopback_ok`, disables validation mode, and restores loopback state.

## Dependencies
The file depends on ethtool and netdevice APIs, sleep/delay helpers, mlx4 command health checks, mlx4 async/interrupt test helpers, `mlx4_en_xmit()`, `mlx4_en_update_loopback_state()`, and `mlx4_en_QUERY_PORT()`. RX-side payload validation is completed by `validate_loopback()` in `en_rx.c`, which checks packet contents and sets `priv->loopback_ok`.

## Integration points
`en_ethtool.c` calls `mlx4_en_ex_selftest()` from its `.self_test` operation and exposes the matching test names. Loopback mode shares state with `en_main.c` loopback flag updates and `en_rx.c` receive filtering. Link and speed tests share query-port state with ethtool link reporting and netdev link-state work.

## Risks
Offline self-tests temporarily manipulate carrier state and loopback flags; they must not race with port restart or feature changes. The loopback transmit path relies on normal `mlx4_en_xmit()` and on RX processing recognizing the exact payload. `mlx4_en_test_link()` and `mlx4_en_test_speed()` map query failures to `-ENOMEM`, which is a coarse error signal. Interrupt tests differ between MSI-X, non-MSI-X, and slave devices.

## Test/build signals
Build signals include ethtool self-test API compatibility and availability of mlx4 health/interrupt test helpers. Runtime signals include `ethtool -t` online tests for interrupts/link/speed, offline tests for register and loopback when `MLX4_DEV_CAP_FLAG_UC_LOOPBACK` is present, successful loopback only above `MLX4_SELFTEST_LB_MIN_MTU`, and correct `ETH_TEST_FL_FAILED` reporting when any subtest fails.
