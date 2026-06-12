# Research: sources/linux/drivers/net/ethernet/ti/am65-cpts.c

## Purpose
- Implements the TI K3 AM65 Common Platform Time Sync driver, including a PTP hardware clock, timestamp FIFO handling, external timestamp/perout/PPS support, ESTF timer outputs, RX/TX packet timestamp matching, and suspend/resume context handling.
- Can be instantiated as a platform driver or created by the CPSW NUSS driver against an embedded CPTS register window.

## Important APIs/Data Structures
- `struct am65_cpts_regs` and `struct am65_genf_regs` describe CPTS MMIO layout, including main time registers, event FIFO registers, generic function outputs, and ESTF outputs.
- `struct am65_cpts` is the driver state: MMIO base, PTP clock info, refclock, event lists, event pool, locks, feature counts, GENF/ESTF enable masks, TX timestamp SKB queue, PPS configuration, and saved suspend context.
- `struct am65_cpts_event` stores FIFO events with timestamp, event metadata, timeout, and list linkage.
- Public exported APIs include `am65_cpts_create()`, `am65_cpts_release()`, `am65_cpts_ns_gettime()`, `am65_cpts_estf_enable()`, `am65_cpts_estf_disable()`, `am65_cpts_rx_timestamp()`, `am65_cpts_prep_tx_timestamp()`, `am65_cpts_tx_timestamp()`, `am65_cpts_phc_index()`, `am65_cpts_suspend()`, and `am65_cpts_resume()`.
- PTP operations are in `am65_ptp_info`: adjfine, adjtime, gettimex64, settime64, enable, and auxiliary timestamp work.

## Control Flow
- Creation allocates state, gets the named `cpts` IRQ, parses OF feature counts and optional refclk mux/PPS config, initializes locks/lists/event pool/TX queue, enables the child `cpts` refclock, sets add value, enables CPTS 64-bit mode and timestamp interrupts, initializes time from real time, registers the PTP clock, and requests the threaded IRQ.
- FIFO reading pops up to `AM65_CPTS_FIFO_DEPTH` events, using the fixed event pool. RX and TX packet timestamp events move to separate timeout-protected lists, push events update the cached timestamp, HW events notify PTP extts/PPS, and TX events schedule the PTP auxiliary worker.
- PTP gettime temporarily disables CPTS interrupts, issues a timestamp push surrounded by system timestamp reads, drains the FIFO, restores interrupts, and returns the cached push timestamp.
- TX timestamping is two-stage: the NUSS TX path calls `am65_cpts_prep_tx_timestamp()` to classify PTP packets and mark `SKBTX_IN_PROGRESS`; TX completion calls `am65_cpts_tx_timestamp()` to queue a referenced SKB; auxiliary work matches queued SKBs against TX events by message type/sequence/port and completes `skb_tstamp_tx()`.
- RX timestamping classifies the incoming SKB, adds port and RX event type bits, drains FIFO under lock, searches RX events, and writes the SKB hardware timestamp if matched.
- ESTF and perout programming convert nanosecond periods to refclock cycles, write compare/length/control/PPM registers, and maintain enable masks.
- Suspend saves control, interrupt, clock select, PPM, current CPTS time, current real time, and GENF/ESTF register blocks, then disables CPTS and the refclock. Resume restores refclock, control, time adjusted by real elapsed suspend time, PPM, and GENF/ESTF registers.

## Dependencies
- Includes clock, clock-provider, IRQ, netdevice, timestamp, OF, platform, PM runtime, PTP classify, and PTP clock kernel APIs.
- Uses only its public interface header `am65-cpts.h` from the local source set.
- Integrates with CPSW NUSS through exported RX/TX timestamp, PHC index, ESTF, and suspend/resume APIs.

## Integration Points
- `am65-cpsw-nuss.c` creates/release CPTS, calls RX/TX timestamp functions from datapath and hwtstamp paths, and forwards suspend/resume.
- `am65-cpsw-qos.c` uses `am65_cpts_ns_gettime()` and ESTF enable/disable as the timing source for taprio/EST gate schedules.
- PTP userspace sees the registered PHC, optional external timestamp inputs, periodic outputs, and PPS capability derived from device tree.

## Risks
- `am65_cpts_ptp_adjfine()` divides by `ppb`; a zero adjustment path is not explicitly guarded in the visible code and should be validated against PTP core call behavior.
- Event pool exhaustion is possible if RX/TX events are not matched or purged before new FIFO events arrive; the code logs and returns an error after purge fails.
- TX timestamp matching depends on packet classification and sequence/message/port metadata; PTP v1 receives special handling that can collapse event bits to the SKB-derived value.
- `am65_cpts_release()` assumes a valid `ptp_clock`; callers must only release successful creations.
- Suspend/resume uses `clk_disable()`/`clk_enable()` after initial `clk_prepare_enable()`, so clock prepare state must remain valid for device lifetime.
- OF PPS validation only allows hardware timestamp indices up to 7 and GENF index up to 1, despite larger register arrays; this is likely hardware or binding-specific and should be preserved intentionally.

## Test/Build Signals
- Build signals include successful module/platform-driver compilation and exported symbol resolution for NUSS and QoS users.
- Probe logs CPTS version, refclock frequency, add value, and PPS presence.
- Runtime signals include `ptp_clock_register()` success, PHC index availability, `phc2sys`/`ptp4l` get/set/adj operations, RX/TX hardware timestamps on PTP traffic, extts/perout/PPS enable behavior, ESTF timer operation for taprio, interrupt-driven FIFO draining, and time continuity across suspend/resume.
