# Research: sources/linux/drivers/net/dsa/hirschmann/hellcreek_hwtstamp.c

## Purpose
`hellcreek_hwtstamp.c` implements Hellcreek per-port hardware timestamping for DSA. It reports timestamping capabilities, validates and stores user hwtstamp configuration, intercepts PTP TX/RX packets, retrieves hardware timestamps through the PTP register block, combines nanosecond hardware values with software-tracked seconds, and delivers timestamps back to networking.

## Important APIs and data structures
- Public DSA-facing functions are `hellcreek_get_ts_info()`, `hellcreek_port_hwtstamp_set()`, `hellcreek_port_hwtstamp_get()`, `hellcreek_port_txtstamp()`, and `hellcreek_port_rxtstamp()`.
- `hellcreek_hwtstamp_work()` is registered as `ptp_clock_info.do_aux_work` by the PTP code.
- `struct hellcreek_port_hwtstamp` from `hellcreek.h` stores state flags, RX queue, TX skb, timeout start, and active config.
- Timestamp register constants and `SKB_PTP_TYPE()` come from `hellcreek_hwtstamp.h`.

## Control flow
Configuration accepts only always-on TX timestamping and PTPv2 event RX timestamping; unsupported requests are normalized when possible or rejected with `-ERANGE`. TX timestamping classifies the outgoing skb, verifies timestamping is enabled, clones the skb, marks TX in progress, stores the start jiffies, and schedules PTP auxiliary work. The worker polls the appropriate port's TX timestamp status register, times out after `TX_TSTAMP_TIMEOUT`, reads the timestamp data when available, combines it with current seconds via `hellcreek_ptp_gettime_seconds()`, clears the in-progress flag, and completes the TX timestamp.

RX timestamping classifies and queues matching PTP packets. Auxiliary work drains the RX queue, reads the nanosecond timestamp that hardware inserted into the PTP header reserved field, clears that field, computes the full timestamp using PTP seconds tracking, stores it in skb hardware timestamp metadata, and reinjects the skb with `netif_rx()`. Setup initializes per-user-port queues and configures timestamp source and inline timestamping in `PR_SETTINGS_C`.

## Dependencies
The file depends on DSA timestamp hooks, PTP packet classification/parsing, skb timestamp APIs, jiffies/time helpers, the Hellcreek PTP read/write helpers, and shared Hellcreek state from `hellcreek.h`.

## Integration points
- DSA ops in `hellcreek.c` call the exported hwtstamp set/get/TX/RX/ts-info functions.
- `hellcreek_ptp.c` schedules `hellcreek_hwtstamp_work()` through the registered PTP clock.
- Hardware timestamp registers are defined in `hellcreek_hwtstamp.h`, while the low-level read/write functions are in `hellcreek_ptp.c`.
- RX timestamp path relies on the Hellcreek tag/DSA receive path to call `port_rxtstamp` with a PTP classification type.

## Risks
- TX timestamping supports only one in-flight timestamp per port; concurrent timestampable packets are silently dropped from timestamping after freeing the clone.
- Only ports 2 and 3 are mapped in `hellcreek_txtstamp_work()`, so platform data with more user ports needs extension.
- RX timestamps are transported through `hdr->reserved2`; any packet format or hardware behavior change can corrupt PTP payload fields if classification is wrong.
- `hellcreek_get_rxts()` starts with one dequeued skb and then dequeues the spliced queue in the loop expression; this unusual pattern merits runtime validation for not skipping the first skb.
- Timestamp seconds reconstruction depends on frequent PTP overflow tracking and correct `last_ts` comparisons.

## Test/build signals
Build requires PTP classify APIs, DSA timestamp hooks, and the local PTP helper declarations. Runtime signals include `ethtool -T` reporting a PHC index and PTPv2 event filters, successful hwtstamp set/get normalization, TX timestamp completion under load and timeout handling, RX PTP packets receiving hardware timestamps, reserved PTP fields being cleared before delivery, and no skb leaks when timestamping is disabled or concurrent TX timestamps occur.
