# Research: sources/linux/drivers/media/cec/platform/s5p/s5p_cec.c

## Purpose
This file is the Linux CEC framework-facing Samsung S5P/Exynos CEC platform driver. It allocates and registers a CEC adapter, manages runtime PM, translates framework callbacks into hardware helper calls, and reports interrupt-driven TX/RX events.

## Important APIs/Data Structures
It uses `struct s5p_cec_dev` from `s5p_cec.h` as driver state and the helper API declared in `exynos_hdmi_cec.h`. The CEC callbacks are `s5p_cec_adap_enable`, `s5p_cec_adap_log_addr`, and `s5p_cec_adap_transmit`. TX/RX state is represented by driver-local state enum values stored in `cec->tx` and `cec->rx`.

## Control Flow
Probe parses the HDMI phandle, allocates state, gets the IRQ, requests a threaded IRQ, gets the `hdmicec` clock, finds the PMU syscon, maps MMIO, allocates/registers the adapter, and registers the notifier. Adapter enable resumes runtime PM, resets hardware, programs divider/thresholds, unmasks interrupts, and enables RX; disable masks interrupts and drops PM runtime. The IRQ top half reads status, classifies TX completion/NACK/error and RX completion/error, copies RX data, clears pending bits, and wakes the thread. The thread reports `cec_transmit_done` or `cec_received_msg`.

## Dependencies
It depends on platform/OF probing, PM runtime, syscon regmap, clocks, threaded IRQs, CEC core, and CEC notifier support. Hardware-specific register operations live in `exynos_hdmi_cecctrl.c`.

## Integration Points
The adapter is named `s5p-cec`, built with the helper object by the local Makefile, and uses HDMI notifier data from the parsed phandle. It exposes connector info through `CEC_CAP_CONNECTOR_INFO`.

## Risks
The split top-half/threaded IRQ state machine relies on shared `cec->tx`/`cec->rx` values without elaborate locking. RX overrun is logged if a previous message was not processed. Runtime PM enable/disable must bracket register access correctly.

## Test/Build Signals
Build signals include successful composite linkage with helper symbols. Runtime signals include probe success, PM resume on adapter enable, correct `cec-ctl --playback` logical addressing, IRQ-driven TX results, RX delivery, and suspend/runtime PM behavior without lost interrupts.
