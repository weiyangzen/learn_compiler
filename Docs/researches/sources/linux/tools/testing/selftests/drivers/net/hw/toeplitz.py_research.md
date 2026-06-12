# Research: sources/linux/tools/testing/selftests/drivers/net/hw/toeplitz.py

## Purpose
This Python driver orchestrates Toeplitz RX hash validation using the companion `toeplitz` C receiver. It tests raw RX hash correctness, RSS queue-to-CPU mapping, and RPS CPU mapping for TCP/UDP over IPv4/IPv6.

## Important APIs and Data Structures
The script uses `EthtoolFamily.rss_get()` / `rss_set()` to force the Toeplitz hash function and clear input transforms, `NetdevFamily.queue_get()` / `napi_get()` to map RX queues to IRQs, sysfs `rps_cpus` files to configure RPS, and `ksft_variants()` to expand protocol/IP/mode combinations.

## Control Flow
Each variant requires the IP version, verifies receive hashing is on, and normalizes RSS configuration to Toeplitz. It builds a receiver command for the C helper and, for RSS mode, passes a comma-separated RX IRQ CPU list; for RPS mode, it selects CPUs not used by RX IRQs, writes an RPS bitmap to all RX queues, and passes that bitmap. It repeatedly sends 20 packets from the remote host while the receiver runs, then prints receiver output.

## Dependencies
The test depends on the compiled `toeplitz` helper, remote `socat`, ethtool RSS netlink, netdev queue/NAPI netlink data, writable RPS sysfs files for RPS mode, and a clean system with no preconfigured RPS/RFS for CPU mapping modes.

## Integration Points
It links high-level kselftest orchestration to the low-level packet-ring verifier. It also exercises ethtool hash-function programming, IRQ affinity discovery, and kernel RPS configuration.

## Risks
CPU mapping validation can be fragile when IRQ affinity is not single-CPU or when background RPS/RFS settings are present. The test temporarily changes RSS hash function/input transforms and RPS CPU masks; defers restore prior settings where possible. Packet generation loops until the helper exits, so receiver readiness and timeout behavior are important.

## Test and Build Signals
Success is a zero exit from the C helper for each variant. Skips occur for missing IP version, missing receive hashing, preconfigured RPS/RFS, insufficient unused CPUs for RPS, or helper build absence.
