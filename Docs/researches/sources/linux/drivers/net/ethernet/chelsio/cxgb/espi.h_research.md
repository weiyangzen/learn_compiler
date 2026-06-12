# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/espi.h

## Purpose

`espi.h` declares the Ethernet SPI interface used by the cxgb driver to configure and monitor the ESPI block between the adapter core and external MACs. It exposes lifecycle, initialization, interrupt, statistics, and monitor helpers implemented by `espi.c`.

## Important APIs/Data Structures

- `struct espi_intr_counts` accumulates ESPI interrupt/error counters: DIP4 errors, RX drops, TX drops, RX overflow, RAM parity errors, and DIP2 parity errors.
- `struct peespi` is an opaque ESPI object. Consumers cannot access its fields directly and must use functions declared here.
- `t1_espi_create()` and `t1_espi_destroy()` allocate and free the ESPI object.
- `t1_espi_init()` configures ESPI for a selected MAC type and port count.
- `t1_espi_intr_enable()`, `t1_espi_intr_clear()`, `t1_espi_intr_disable()`, and `t1_espi_intr_handler()` provide the interrupt control path.
- `t1_espi_get_intr_counts()` exposes accumulated counters for ethtool statistics.
- `t1_espi_get_mon()` and `t1_espi_get_mon_t204()` read ESPI monitor counters used by the T2/T204 stuck-packet workaround in `sge.c`.

## Control Flow

The expected lifecycle is create, initialize with MAC type and number of ports, enable interrupts when the adapter starts, handle/clear interrupts through the slow interrupt path, read counters for statistics, and destroy during adapter teardown. Monitor reads are auxiliary and can be polled by a timer-based workaround rather than by the main interrupt path.

## Dependencies

The header includes `common.h` for `adapter_t` and uses `u32`/`u8` types. The implementation depends on register definitions from `regs.h`, but this header keeps that detail out of callers.

## Integration Points

- `cxgb2.c` exposes ESPI counters through ethtool if `adapter->espi` exists.
- `sge.c` calls the monitor helpers from its T2 ESPI workaround timer.
- `espi.c` provides the backing implementation and maps MAC types such as PM3393, VSC7321, and IXF1010 to ESPI register setup.
- Interrupt integration is through platform-level ESPI interrupt bits and the adapter slow interrupt path.

## Risks

Because `struct peespi` is opaque, callers are insulated from layout changes, but they must respect initialization ordering. Monitor helpers have a `wait` flag and may fail or return zero if they cannot acquire the ESPI lock without waiting. Statistics are raw software counters and can wrap over long uptimes because fields are `unsigned int`.

## Test/Build Signals

Compile-time signals include matching prototypes between this header and `espi.c` and successful linkage from `cxgb2.c` and `sge.c`. Runtime signals include ESPI initialization success, correct ethtool ESPI counter reporting, interrupt counters increasing for real ESPI error conditions, and T204 monitor reads not timing out or disrupting traffic.
