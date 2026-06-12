# Research: sources/linux/drivers/net/ethernet/seeq/ether3.c

## Purpose
- Implements the Acorn/ANT Ether3 Ethernet driver for SEEQ NQ8005-based expansion cards on Acorn machines.
- Handles expansion-card probing, MAC address extraction from card ROM, SEEQ register setup, local buffer-memory management, packet TX/RX, IRQ handling, multicast/promiscuous mode, timeout recovery, LED timer behavior, and module registration.

## Important APIs/Data Structures
- `ether3_probe()` is the expansion-card probe path that requests resources, allocates a netdev/private state, maps card memory, reads the MAC address, detects bus width, initializes/test card RAM, registers the netdev, and stores driver data.
- `ether3_open()` and `ether3_close()` request/free IRQs, reset hardware state, start/stop RX/TX, and control the netdev queue.
- `ether3_sendpacket()` writes an skb into SEEQ local transmit buffer memory, builds TX headers/chains, starts TX when needed, and stops the queue when the software ring is full.
- `ether3_rx()` walks receive buffer-chain entries, filters looped-back source addresses, copies packets into skbs, updates stats, and restarts RX if the chip went offline.
- `ether3_tx()` reclaims completed transmit slots and updates TX/collision/error stats.
- `ether3_netdev_ops` wires netdev operations for open, close, transmit, receive-mode changes, timeout, address validation, and MAC address changes.

## Control Flow
- Module init registers an `ecard_driver`; matching cards call `ether3_probe()`.
- Probe maps the SEEQ register window, resets the card, tests 8-bit and 16-bit bus access through `REG_RECVPTR`, rejects unsupported 8-bit cards, runs two RAM tests, and registers the netdev.
- Open requests the card IRQ, resets RX/TX state, writes the station address, configures receive mode/end pointers, enables RX interrupts, starts RX, and starts the queue.
- IRQ handling reads `REG_STATUS`, acknowledges RX/TX interrupt bits, calls `ether3_rx(dev, 12)` and/or `ether3_tx(dev)`, and returns whether an interrupt was handled.
- TX queues up to 16 fixed-size local buffer slots, writes packet data and chain pointers through `REG_BUFWIN`, starts hardware TX if idle, and frees the skb immediately after copying.
- Remove unregisters the netdev, deletes the LED timer, frees the netdev, and releases expansion-card resources.

## Dependencies
- Uses Acorn expansion-card APIs and headers: `struct expansion_card`, `ecard_request_resources()`, `ecardm_iomap()`, `ecard_readchunk()`, `ecard_register_driver()`, and `ecard_id` matching.
- Uses Linux netdev, etherdevice, skb, IRQ, timer, I/O accessor, delay, and module APIs.
- Depends on `ether3.h` for register offsets, bit definitions, buffer memory layout, private state, and card data definitions.

## Integration Points
- Built when `CONFIG_ARM_ETHER3` selects `ether3.o` in the SEEQ Makefile.
- Matches expansion-card IDs for ANT Ether3 and EtherB variants, using `struct ether3_data` to choose base offsets.
- Exposes a standard Ethernet netdev once registered; packet delivery uses legacy `netif_rx()` rather than NAPI.
- Reads MAC address from the expansion-card chunk directory and sets it with `eth_hw_addr_set()`.

## Risks
- The driver depends on timing delays around register I/O because the SEEQ8005 does not tolerate fast access; removing or changing delays can break hardware.
- `ether3_addr()` return value is ignored in probe, so a failed MAC read can leave address state dependent on stack/local contents.
- RX/TX paths perform manual pointer arithmetic and local buffer-chain management; bad pointers are detected but can still require RX restart and packet drops.
- The timeout value is very short (`5 * HZ / 100`), and timeout recovery resets software TX pointers without a full hardware reinitialization.
- The driver rejects 8-bit cards and is tightly bound to Acorn expansion-card architecture headers.

## Test/Build Signals
- Successful probe prints card name, expansion slot, and MAC address after `register_netdev()`.
- Failure signals include invalid MAC address message, unsupported 8-bit card message, inability to identify bus width, RAM test failures, and IRQ request failure.
- Runtime validation includes RX/TX interrupts firing, queue wake/stop behavior, increasing RX/TX stats, LED timer activity, and no `setbuffer broken` or `bad next pointer` diagnostics.
