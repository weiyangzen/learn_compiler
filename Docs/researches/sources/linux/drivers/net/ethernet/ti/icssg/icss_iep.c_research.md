# Research: sources/linux/drivers/net/ethernet/ti/icssg/icss_iep.c

## Purpose

`icss_iep.c` implements the TI ICSS Industrial Ethernet Peripheral timer as a PTP hardware clock and firmware timebase. It abstracts SoC-specific IEP register layouts through regmap, supports 32/64-bit counters, frequency/time adjustment, PPS/perout, external timestamp enablement through firmware ops, compare interrupts, and client acquisition through DT phandles.

## Important APIs/Data Structures

- Exported APIs: `icss_iep_get_idx()`, `icss_iep_get()`, `icss_iep_put()`, `icss_iep_init()`, `icss_iep_exit()`, `icss_iep_init_fw()`, `icss_iep_exit_fw()`, `icss_iep_get_count_low()`, `icss_iep_get_count_hi()`, and `icss_iep_get_ptp_clock_idx()`.
- `icss_iep_ptp_info` supplies PHC operations for fine adjustment, time adjustment, get/set time, and PTP feature enablement.
- `struct icss_iep_clockops` lets firmware-backed clients override settime, adjtime, gettime, perout, and external timestamp operations.
- Platform data tables encode register offsets and feature flags for AM654, AM57xx, and AM335x/AM437x style IEP blocks.
- Compare/capture interrupt support uses `cap_cmp_irq` and work item `icss_iep_cap_cmp_work()` to schedule PPS events and advance CMP1.

## Control Flow

- Probe maps the IEP resource, optionally requests `iep_cap_cmp` IRQ, gets the reference clock, computes the default increment, loads match data, initializes a custom regmap over MMIO accessors, initializes the PHC info/mutex, stores driver data, and disables the counter.
- Clients acquire an IEP via `ti,iep` phandle with `icss_iep_get_idx()`, which enforces single-client ownership with `client_np`; `icss_iep_put()` releases it and drops the device reference.
- `icss_iep_init()` sets clock ops/data, compensation defaults, optional slow compensation, advertises perout/PPS/extts capabilities based on hardware and firmware ops, enables normal or shadow counter mode, initializes time to real time, and registers the PTP clock.
- `icss_iep_init_fw()` starts the counter for firmware use without PHC registration; `icss_iep_exit_fw()` disables it.
- PHC get/set paths serialize through `ptp_clk_mutex`; time-sensitive get/set use raw `readl()`/`writel()` rather than regmap.
- Perout/PPS setup programs CMP1 and SYNC registers directly or delegates calculation to firmware ops; compare IRQ clears CMP1 status and schedules work to send PTP PPS events and arm the next boundary.

## Dependencies

- Linux PTP clock, timekeeping, platform, OF, clocks, interrupts, workqueues, regmap, and MMIO APIs.
- Register and public state definitions from `icss_iep.h`.
- Firmware clients can provide `struct icss_iep_clockops`; ICSSG Ethernet code is the expected primary client.

## Integration Points

- ICSSG PRU Ethernet code acquires the IEP via DT, initializes it either for firmware-only use or as a PHC, and can use the PHC index for timestamp reporting.
- PTP user space interacts through `ptp_clock_register()` after `icss_iep_init()`.
- Perout/PPS and external timestamp capabilities are exposed only if hardware flags and/or firmware ops allow them.

## Risks

- `icss_iep_ptp_adjfine()` divides by `ppb`; a zero `scaled_ppm` path appears vulnerable to divide-by-zero unless guarded elsewhere.
- `icss_iep_get_idx()` visibly calls `of_find_device_by_node()` twice in this snapshot, leaking/overwriting the first returned device reference if literal.
- `icss_iep_exit()` disables the IEP before disabling active PPS/perout; ordering should be audited for in-flight work/IRQ interactions.
- Perout/PPS share CMP1 and are mutually exclusive through software flags; races are mitigated by the mutex but callers must respect returned `-EBUSY`.
- Some helper writes appear duplicated in this snapshot, which is low-risk if harmless but a useful static-review signal.

## Test/Build Signals

- Build coverage should include ICSS IEP as a module/built-in with OF match data for AM654, AM57xx, and AM335x/AM437x variants.
- Runtime signals include successful phandle acquisition/release, PHC registration, stable get/set/adjtime/adjfine, PPS/perout operation with compare IRQ, external timestamp enable delegation, and firmware-only init/exit.
- Static and runtime tests should specifically cover zero frequency adjustment, unavailable IEP probe deferral, single-client enforcement, and compare interrupt cleanup.
