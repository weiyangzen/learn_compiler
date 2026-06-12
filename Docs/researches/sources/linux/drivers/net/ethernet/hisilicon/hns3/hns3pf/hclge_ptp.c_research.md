# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_ptp.c

## Purpose

`hclge_ptp.c` implements Precision Time Protocol hardware timestamping and PHC registration for the HNS3 PF driver. It manages the PTP clock lifecycle, hardware cycle/frequency adjustment, time get/set/adjust operations, TX and RX packet hardware timestamp delivery, timestamping mode configuration, and PTP interrupt enablement.

## Important APIs and Data Structures

- PHC operations installed in `ptp_clock_info`: `hclge_ptp_adjfine()`, `hclge_ptp_adjtime()`, `hclge_ptp_gettimex()`, and `hclge_ptp_settime()`.
- Packet timestamp APIs: `hclge_ptp_set_tx_info()`, `hclge_ptp_clean_tx_hwts()`, and `hclge_ptp_get_rx_hwts()`.
- Userspace timestamp config APIs: `hclge_ptp_get_cfg()`, `hclge_ptp_set_cfg()`, and `hclge_ptp_get_ts_info()`.
- Hardware command helpers: `hclge_ptp_int_en()`, `hclge_ptp_cfg_qry()`, and `hclge_ptp_cfg()`.
- Lifecycle APIs: `hclge_ptp_init()` and `hclge_ptp_uninit()`.
- Uses `struct hclge_ptp` for clock pointer, current skb under TX timestamping, flags, MMIO base, timestamp config, spinlock, hardware config bits, cycle parameters, and counters.

## Control Flow

Initialization starts in `hclge_ptp_init()`. If the AE device lacks the PTP capability bit, it returns success without creating a clock. Otherwise it allocates/registers the PHC with `hclge_ptp_create_clock()`, reads the hardware cycle denominator/numerator/quotient, enables PTP interrupts, sets the PTP enable flag, resets frequency adjustment to zero, applies the current timestamp mode, initializes PHC time from `ktime_get_real_ts64()`, and sets `HCLGE_STATE_PTP_EN`. Any failure after clock creation disables interrupt/flags as needed and destroys the clock.

TX timestamping is single outstanding skb based. `hclge_ptp_set_tx_info()` checks that PTP exists, TX timestamping is enabled, and `HCLGE_STATE_PTP_TX_HANDLING` is clear. It then stores a referenced skb and start jiffies. `hclge_ptp_clean_tx_hwts()` reads TX timestamp registers, reports the timestamp with `skb_tstamp_tx()`, frees the skb, updates counters, and clears the TX handling bit.

RX timestamping takes low seconds and nanoseconds from the descriptor path, reads high seconds from a PTP register under the spinlock, builds a full nanosecond timestamp, writes it into `skb_hwtstamps()`, and updates RX counters.

Timestamp mode configuration validates TX and RX filters, normalizes broad PTP filters to supported hardware modes, builds `ptp_cfg`, writes it through `HCLGE_OPC_PTP_MODE_CFG`, then updates flags and cached config. Time adjustment either writes a small signed nanosecond delta to adjustment registers or falls back to get/set time for deltas larger than the hardware nanosecond mask.

## Dependencies

- Includes `hclge_main.h` and `hnae3.h`; through the header it uses PTP register definitions from `hclge_ptp.h`.
- Linux PTP, skb timestamp, net timestamp, spinlock, jiffies, timespec, and ptp clock APIs.
- Firmware command opcodes `HCLGE_OPC_PTP_INT_EN` and `HCLGE_OPC_PTP_MODE_CFG`.
- AE device capability bit `HNAE3_DEV_SUPPORT_PTP_B` and driver state bits from `hclge_main.h`.

## Integration Points

- Netdev timestamp ioctls/ethtool call `hclge_ptp_get_cfg()`, `hclge_ptp_set_cfg()`, and `hclge_ptp_get_ts_info()` through the HNAE3 client ops.
- TX data path calls `hclge_ptp_set_tx_info()` before requesting a hardware timestamp and interrupt/service code calls `hclge_ptp_clean_tx_hwts()` when hardware reports one.
- RX data path calls `hclge_ptp_get_rx_hwts()` when descriptors contain timestamp fields.
- PF probe/reset paths call init/uninit to register/unregister the PHC and reprogram hardware mode/time.
- Hardware MMIO base is derived from `hdev->hw.hw.io_base + HCLGE_PTP_REG_OFFSET`.

## Risks

- Only one TX timestamp can be outstanding; additional TX timestamp requests are skipped while `HCLGE_STATE_PTP_TX_HANDLING` is set.
- `hclge_ptp_get_rx_hwts()` reconstructs high seconds from a register because descriptors lack those bits; a rollover between descriptor capture and register read can produce an edge-case timestamp error.
- `hclge_ptp_int_en()` and `hclge_ptp_cfg_qry()` cast `desc.data` before descriptor initialization; this relies on the later setup not invalidating the local pointer, but it is a fragile style.
- `hclge_ptp_adjtime()` negates `delta`; the most negative `s64` would overflow if ever passed.
- Uninit frees any pending TX skb and destroys the devm-allocated PTP object; callers must not use `hdev->ptp` after uninit.
- Hardware cycle denominator zero aborts initialization, so firmware register validity is critical.

## Test and Build Signals

- Build with `CONFIG_PTP_1588_CLOCK` and timestamping support should compile the PHC operations.
- Runtime probe should log successful PHC initialization only on devices advertising PTP support.
- `ethtool -T` should show hardware TX/RX timestamping and a valid PHC index.
- `hwstamp_ctl` or equivalent should accept supported TX/RX filters and reject unsupported filters with `-ERANGE`.
- PHC tests should cover `clock_gettime`, `clock_settime`, frequency adjustment, small and large time adjustment, TX timestamp completion, RX timestamp capture, and init/uninit across reset.
