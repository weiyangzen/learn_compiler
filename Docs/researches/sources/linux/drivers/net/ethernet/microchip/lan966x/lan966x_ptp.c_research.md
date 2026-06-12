# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_ptp.c

## Purpose

`lan966x_ptp.c` implements LAN966x hardware timestamping and PTP Hardware Clock support. It programs PTP time-of-day domains, registers PHCs, handles Tx two-step timestamp FIFO interrupts, annotates Rx skbs, configures external timestamp and periodic-output pins, and installs VCAP traps so PTP packets reach the CPU when timestamping is enabled.

## Important APIs/Data Structures

- `lan966x_ptp_init()` and `lan966x_ptp_deinit()` register/unregister the PHCs, initialize locks and per-port Tx timestamp queues, and configure nominal clock increments.
- `lan966x_ptp_hwtstamp_set()` and `lan966x_ptp_hwtstamp_get()` implement netdev hardware timestamp configuration through `struct kernel_hwtstamp_config`.
- `lan966x_ptp_setup_traps()` adds or removes VCAP CPU-copy rules for L2, IPv4, and IPv6 PTP traffic.
- `lan966x_ptp_txtstamp_request()` classifies outgoing PTP skbs, assigns rewrite operations and timestamp IDs, and queues two-step frames.
- `lan966x_ptp_irq_handler()` matches hardware two-step FIFO entries back to queued skbs and reports Tx timestamps.
- `lan966x_ptp_gettime64()`, `lan966x_ptp_settime64()`, `lan966x_ptp_adjtime()`, and `lan966x_ptp_adjfine()` are PHC clock operations.
- `lan966x_ptp_perout()`, `lan966x_ptp_extts()`, and `lan966x_ptp_ext_irq_handler()` manage shared PTP pins.

## Control Flow

Initialization exits early when `lan966x->ptp` is disabled. Otherwise it registers one `ptp_clock_info` clone per PHC domain, initializes spinlocks and a mutex, disables master counters, writes the nominal 5.59 ns TOD increment into all domains, re-enables counters, and initializes per-port `tx_skbs` queues.

Rx timestamping is enabled by `lan966x_ptp_hwtstamp_set()` and VCAP trap setup. Supported Rx filters collapse to `HWTSTAMP_FILTER_ALL`; unsupported Tx/Rx modes return `-ERANGE`. VCAP trap helpers either create rules with CPU copy and mask replacement actions or update the ingress-port mask on existing shared PTP rules.

Tx timestamp requests classify skbs with `ptp_classify_raw()` and `ptp_parse_header()`. Non-PTP or one-step-capable Sync frames get immediate rewrite metadata only. Two-step frames receive a timestamp ID, are queued under the per-port skb queue, and increment the global `ptp_skbs` count under `ptp_ts_id_lock`.

The two-step IRQ handler drains up to `LAN966X_MAX_PTP_ID` FIFO records. It reads the Tx port and delay timestamp, advances to the FIFO entry carrying the skb ID, finds the queued skb, converts the hardware nanosecond value into a full time using the current TOD seconds, calls `skb_tstamp_tx()`, and frees the skb.

PHC time operations serialize PTP register access with `ptp_clock_lock`. Small `adjtime` deltas use the hardware DELTA action; larger deltas fall back to gettime plus settime.

## Dependencies

- PTP core APIs from `<linux/ptp_classify.h>` and PHC types in the kernel.
- VCAP client APIs from `vcap_api.h` and `vcap_api_client.h`.
- Driver structures and register helpers from `lan966x_main.h`.
- IFH rewrite operation and PDU type constants used by the Tx injection path.

## Integration Points

- Netdev timestamp ioctls configure this file through the driver hwtstamp hooks.
- The packet Tx path consumes `LAN966X_SKB_CB(skb)->rew_op`, `pdu_type`, and `ts_id` prepared here.
- The packet Rx path calls `lan966x_ptp_rxtstamp()` with the source port and hardware timestamp from the extraction header.
- VCAP offload infrastructure stores the PTP trap rules using `VCAP_USER_PTP`.
- TAPRIO depends on `lan966x_ptp_gettime64()` and `lan966x_ptp_get_period_ps()` for base-time and state-machine timing.

## Risks

- Tx timestamp matching depends on correct FIFO ordering: a Tx timestamp record is followed by an ID record. FIFO overflow only emits `WARN_ON`, so lost records can leave skbs queued until timeout cleanup.
- `lan966x_ptp_txtstamp_release()` decrements `port->ts_id`; callers must use it only for requests that actually reserved an ID.
- PTP pins are shared across PHC domains, so `lan966x_ptp_verify()` must reject conflicting pin use or domains can steal each other's external signals.
- Time conversion handles negative nanosecond encodings manually; regressions here create off-by-one-second timestamps.
- VCAP PTP rule IDs are fixed high IDs and must remain outside normal user rule ranges.

## Test/Build Signals

- Build signal: PHC callbacks, VCAP rule APIs, and generated PTP register fields must compile together.
- Runtime signal: `ptp4l`, `phc2sys`, `hwstamp_ctl`, and `testptp` should exercise hwtstamp configuration, PHC get/set/adj, perout, and extts.
- Packet tests should verify L2, IPv4, IPv6, event-port, and general-port PTP trapping, plus Tx one-step and two-step timestamp delivery.
- Stress tests should cover many outstanding Tx timestamp requests, FIFO overflow handling, stale skb timeout cleanup, and PHC pin conflicts across domains.
