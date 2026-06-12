# Research: sources/linux/drivers/net/wireless/ath/ath12k/ce.h

## Purpose

`ce.h` defines the ath12k Copy Engine public interface and shared host/firmware configuration structures. It describes CE counts, attributes, pipe directions, device-specific interrupt-enable register addresses, ring index helpers, per-ring/per-pipe state, and exported CE management APIs.

## Important APIs and Data Structures

Key constants include `CE_COUNT_MAX`, `CE_ATTR_BYTE_SWAP_DATA`, `CE_ATTR_DIS_INTR`, `ATH12K_CE_USAGE_THRESHOLD`, `PIPEDIR_*`, `CE_RING_IDX_INCR()`, and `ATH12K_CE_RX_POST_RETRY_JIFFIES`. `struct service_to_pipe` and `struct ce_pipe_config` are little-endian host-to-target configuration records shared with firmware. `struct ce_attr` describes host CE ring sizing, maximum source size, flags, and receive callback.

Runtime structures are `struct ath12k_ce_ring`, `struct ath12k_ce_pipe`, and `struct ath12k_ce`. `ath12k_ce_ring` owns DMA-coherent descriptor addresses, HAL ring id, ring indexes, and a flexible skb pointer array. `ath12k_ce_pipe` ties one logical CE to source, destination, and status rings plus callbacks. `ath12k_ce` aggregates all pipes and the CE spinlock.

## Control Flow

This header does not execute logic, but it defines the lifecycle used by `ce.c`: allocate rings with `ath12k_ce_alloc_pipes()`, initialize them with `ath12k_ce_init_pipes()`, post receive buffers with `ath12k_ce_rx_post_buf()`, service interrupts with `ath12k_ce_per_engine_service()`, send skbs with `ath12k_ce_send()`, poll interrupt-disabled send completions with `ath12k_ce_poll_send_completed()`, and tear down with cleanup/free helpers.

## Dependencies

The header forward-declares `struct ath12k_base` and uses kernel types such as `dma_addr_t`, `struct sk_buff`, `struct work_struct`, `struct timer_list`, and `spinlock_t` through surrounding ath12k includes. It also references `struct ath12k_hp_update_timer`, supplied outside this file.

## Integration Points

Hardware parameter tables provide arrays of `struct ce_attr` and firmware-facing `struct ce_pipe_config`. QMI startup uses service-to-pipe and CE shadow configuration data. HTC/WMI/DP code sends through CE APIs, while HIF interrupt dispatch services individual CE engines. Core teardown and recovery use the cleanup APIs declared here.

## Risks

`struct ce_pipe_config` and `struct service_to_pipe` are shared with firmware, so field order, sizes, and endianness are ABI-sensitive. Ring entry counts are documented as power-of-two requirements; callers that provide non-power-of-two values must rely on implementation-side rounding. The flexible skb array in `ath12k_ce_ring` requires allocation sizes to match `nentries`. Register address constants are SoC-specific and must remain aligned with hardware definitions.

## Test and Build Signals

Compile signals are mostly type and prototype consistency across CE users. Runtime validation comes from successful firmware boot, CE ring setup, interrupt delivery, and traffic movement. Configuration errors tend to surface as CE initialization failures, QMI startup failures, RX post failures, or stalled HTC/WMI communication.
