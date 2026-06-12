# Research: sources/linux/drivers/net/ethernet/ti/cpts.h

## Purpose

`cpts.h` declares the public interface and hardware layout for the TI CPTS PTP timestamp block. It lets Ethernet drivers use CPTS when `CONFIG_TI_CPTS` is enabled while compiling to harmless stubs when the feature is disabled.

## Important APIs/Data Structures

- `struct cpsw_cpts` maps the CPTS MMIO register block, including control, refclk mux select, timestamp push/load, interrupt status/enable, event pop, and event timestamp fields.
- Register bit macros describe ID/version fields, control bits, event type fields, PTP message type fields, and sequence ID fields.
- Event type enum values cover push, rollover, half rollover, hardware external timestamp, RX timestamp, and TX timestamp events.
- `struct cpts_event` stores queued FIFO events with raw high/low words, converted timestamp, timeout, and list linkage.
- `struct cpts` is the driver state shared with `cpts.c`: device/MMIO pointers, PTP clock state, cycle/time counters, event lists, TX timestamp SKB queue, refclk, locking, IRQ-poll mode, and external timestamp state.
- Public helpers include timestamp, lifecycle, interrupt, and `cpts_can_timestamp()`/`cpts_set_irqpoll()` APIs.

## Control Flow

- With `CONFIG_TI_CPTS` enabled, callers create a `struct cpts`, register it as a PHC, call RX/TX timestamp helpers during packet paths, optionally handle miscellaneous interrupts, then unregister and release it.
- `cpts_can_timestamp()` classifies raw SKBs with `ptp_classify_raw()` and returns true for PTP traffic only.
- With `CONFIG_TI_CPTS` disabled, the same symbols are inlined as no-ops or safe defaults so dependent Ethernet drivers can compile without conditional call sites.

## Dependencies

- Header dependencies include Linux clock, clocksource, device, OF, PTP clock, SKB, PTP classifier, list, and timecounter APIs.
- The implementation side depends on the register names and bitfield macros defined here.

## Integration Points

- `cpts.c` consumes every non-stub declaration and structure in this header.
- TI Ethernet drivers include this header to timestamp PTP SKBs, expose PHC information through ethtool/netdev timestamp paths, and select IRQ polling behavior.
- The fallback stubs are an integration contract for builds where CPTS support is optional.

## Risks

- `struct cpts` is exposed rather than opaque, so external users could couple to internals if they include this header broadly.
- `cpts_can_timestamp()` only checks PTP classification; it does not consider device RX/TX timestamp enable flags, so callers must gate use correctly.
- The disabled stubs return success from `cpts_register()` and `NULL` from `cpts_create()`, which is convenient but requires callers to tolerate absent hardware support.

## Test/Build Signals

- Build matrix should include `CONFIG_TI_CPTS=y/m` and disabled configurations to validate both real declarations and stubs.
- Header consumers should compile without unresolved symbols when CPTS is disabled.
- Functional coverage is indirect through `cpts.c` PHC registration and Ethernet driver timestamp tests.
