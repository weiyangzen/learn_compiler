# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_selftest.c

## Purpose

`en_selftest.c` implements mlx5e ethtool self-tests. It provides link state, link speed, health, and optional IPv4 UDP loopback tests, plus helper entry points for reporting available self-test names and counts to ethtool.

The file is intentionally small and user-triggered, but it temporarily changes local loopback and TIR loopback state during the packet loopback test, so cleanup and condition checks are important.

## Important APIs and Data Structures

- `mlx5e_self_test()` is the ethtool test runner. It locks `priv->state_lock`, runs enabled tests, stores per-test results in the caller-provided buffer, and sets `ETH_TEST_FL_FAILED` when any result is nonzero.
- `mlx5e_self_test_fill_strings()` emits test names through `ethtool_puts()` and returns the number of currently available tests.
- `mlx5e_self_test_num()` returns the dynamic test count.
- `mlx5e_test_health_info()` reports whether `priv->mdev->priv.health.fatal_error` is set.
- `mlx5e_test_link_state()` checks `netif_carrier_ok()` and vport state from `mlx5_query_vport_state()`.
- `mlx5e_test_link_speed()` checks carrier and calls `mlx5e_port_linkspeed()`.
- Under `CONFIG_INET`, `mlx5e_test_loopback()` constructs and transmits a UDP test SKB and waits for packet tap validation.
- `struct mlx5ehdr` is the test payload header carrying version and magic.
- `struct mlx5e_lbt_priv` stores a temporary `packet_type`, completion, loopback result, and the original local loopback state.
- `struct mlx5e_st` describes each self-test: ethtool name, test function, and optional condition function.

## Control Flow

`mlx5e_self_test()` iterates over `mlx5e_sts`. For each entry, it evaluates `cond_func` when present, skips unsupported tests, logs start/end, runs the test function, and writes the result into `buf`. After unlocking, it scans executed results and marks the ethtool test failed if any result is nonzero.

The loopback test first requires the netdev to be opened. Setup queries current NIC vport local loopback, enables it if needed, enables TIR loopback steering with `mlx5e_modify_tirs_lb()`, initializes a completion, registers a `packet_type` receiver for IPv4 on the device, and returns control to the sender path. The sender builds an Ethernet/IPv4/UDP packet addressed to the netdev MAC, with UDP discard port 9 and a mlx5-specific magic payload. It transmits on queue 0 with `dev_queue_xmit()` and waits up to 200 ms for validation. Cleanup removes the packet tap, disables TIR loopback, and restores local loopback if this test enabled it.

Packet validation linearizes the received SKB, checks destination MAC, confirms UDP over IPv4, validates destination port 9, checks the magic payload, marks `loopback_ok`, completes the wait, and frees the SKB.

## Dependencies

The file depends on Linux Ethernet/IP/UDP SKB helpers, ethtool self-test conventions, packet taps (`dev_add_pack()`/`dev_remove_pack()`), completions, and mlx5 core operations for health, vport state, local loopback, TIR loopback, link speed, switchdev mode, and scalable device checks.

The UDP loopback code is compiled only under `CONFIG_INET`. Without it, only link, speed, and health tests are present.

## Integration Points

- The ethtool ops layer calls `mlx5e_self_test()`, `mlx5e_self_test_fill_strings()`, and `mlx5e_self_test_num()`.
- Link tests integrate with netdev carrier state and mlx5 vport/link-speed query APIs.
- Health test integrates with `struct mlx5_core_health` under `priv->mdev`.
- Loopback integrates with NIC vport local loopback, TIR loopback steering, normal TX (`dev_queue_xmit()`), RX packet taps, and the netdev MAC address.
- Conditions skip loopback in switchdev mode and when an mlx5 scalable device is present.

## Risks

- Loopback setup changes device state. If cleanup ordering is wrong, local loopback or TIR loopback could remain altered after a failed test.
- The packet tap consumes matching IPv4 packets during the test. The validator must be strict enough to avoid false success from unrelated traffic.
- Test availability is dynamic. `fill_strings()`, `self_test_num()`, and `self_test()` all apply condition functions, so callers must tolerate counts changing with mode or device state.
- `mlx5e_self_test()` holds `priv->state_lock` while tests run, including up to the loopback timeout. This serializes state changes but can delay other operations.
- Loopback returns boolean failure as `1` when timeout occurs, while setup/transmit/allocation failures return negative errors or TX return codes. Consumers should treat any nonzero value as failure.

## Test and Build Signals

- Build signals include successful compilation with `CONFIG_INET` enabled and disabled.
- Runtime ethtool output should list "Link Test", "Speed Test", "Health Test", and conditionally "Loopback Test".
- A healthy open interface with carrier up should return zero for link, speed, and health tests; fatal health errors, carrier down, or vport down should produce nonzero results.
- Loopback-specific validation should cover open versus down device, switchdev/scalable-device skip behavior, allocation failure, TX failure, timeout, and cleanup after setup failure.
