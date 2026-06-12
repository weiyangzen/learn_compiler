# Research: sources/linux/tools/testing/selftests/drivers/net/hw/toeplitz.c

## Purpose
This C helper verifies hardware RX hash values against a software Toeplitz implementation. Optionally, it also verifies that RSS maps hashes to expected RX-queue IRQ CPUs or that RPS maps hashes to expected software CPUs.

## Important APIs and Data Structures
`struct ring_state` tracks each PF_PACKET socket, mmaped TPACKET_V3 ring, block index, and fanout CPU. Global arrays hold `rx_irq_cpus`, `rps_silo_to_cpu`, the RSS Toeplitz key, and the RSS indirection table. The program uses PF_PACKET, `PACKET_FANOUT_CPU`, `TPACKET_V3`, classic socket filters, and generated YNL ethtool RSS bindings.

## Control Flow
`main()` parses options, optionally opens a sink socket, creates one packet ring per CPU, signals readiness with `ksft_ready()`, processes rings until enough packets with hashes are observed or timeout expires, then returns the number of verification errors. For each packet, `verify_rxhash()` extracts the IP addresses and ports, computes the Toeplitz hash from the four-tuple and key, compares it with `tp_rxhash`, and optionally checks RSS or RPS CPU mapping.

## Dependencies
The helper depends on Linux packet sockets, mmaped TPACKET_V3 rings, PACKET fanout, kernel support for RX hash fill, ethtool YNL generated headers, `kselftest.h`, and root privileges for packet capture. It is normally driven by `toeplitz.py`.

## Integration Points
`toeplitz.py` launches this binary as the receiver, supplies interface, port, protocol, IP version, timeout, RSS IRQ CPU list, or RPS bitmap, and sends traffic from the remote endpoint. The helper also directly queries ethtool RSS netlink when no key is supplied.

## Risks
The software hash assumes a fixed four-tuple layout and configured Toeplitz function with no input transform. CPU mapping checks require IRQ affinity to be a single CPU per RX queue and require RPS bitmap size within `RPS_MAX_CPUS`. TPACKET and fanout setup is low-level and can fail on constrained systems.

## Test and Build Signals
The binary succeeds with exit code 0 after receiving at least 10 verifiable frames and no hash or CPU-mapping errors. It prints pass/nohash/fail counts. Build requires the selftest C build to generate the `toeplitz` executable and ethtool user bindings.
