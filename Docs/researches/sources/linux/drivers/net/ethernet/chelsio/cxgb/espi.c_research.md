# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/espi.c

## Purpose

`espi.c` implements the Ethernet SPI block for the Chelsio T1/T2 cxgb adapter. It configures ESPI calendars, watermarks, training, port counts, MAC-specific modes, T2 TRICN settings, ESPI interrupt masking/clearing/counting, and monitor reads used by the T2/T204 stuck-packet workaround.

## Important APIs/Data Structures

- `struct peespi` holds the adapter backpointer, accumulated `struct espi_intr_counts`, a shadow `misc_ctrl` value, and a spinlock for monitor selection.
- `ESPI_INTR_MASK` groups ESPI error/drop/overflow/parity interrupt bits.
- `MON_MASK` covers monitor-port, direction, and interface selection bits in `A_ESPI_MISC_CONTROL`.
- `tricn_write()` and `tricn_init()` program T2 TRICN configuration through `A_ESPI_CMD_ADDR` and `A_ESPI_GOSTAT`.
- `t1_espi_intr_enable()`, `t1_espi_intr_disable()`, `t1_espi_intr_clear()`, and `t1_espi_intr_handler()` control interrupt delivery and update software counters.
- `espi_setup_for_pm3393()`, `espi_setup_for_vsc7321()`, and `espi_setup_for_ixf1010()` apply MAC-specific ESPI settings.
- `t1_espi_init()` is the main configuration entry point.
- `t1_espi_get_mon()` and `t1_espi_get_mon_t204()` read ESPI monitor counters with optional blocking lock acquisition.

## Control Flow

Initialization disables training by default, programs burst and miscellaneous controls based on chip generation, dispatches to a MAC-specific setup helper, enables RX status reporting, and for T2 initializes TRICN plus monitor defaults. Interrupt enable writes the ESPI interrupt mask unless the adapter is T1B, where a hardware bug prevents safe ESPI interrupts. The interrupt handler reads ESPI status, increments matching counters, performs required clear-on-read for DIP2 parity, and writes status back to clear the source. Monitor functions temporarily select a monitored port/direction, read `A_ESPI_SCH_TOKEN3`, and restore the shadowed control value.

## Dependencies

The file includes `common.h`, `regs.h`, and `espi.h`. It depends on adapter register I/O (`readl()`/`writel()`), chip predicates (`t1_is_T1B()`, `is_T2()`), MAC-type constants, port counts in adapter parameters, and kernel spinlocks/allocation.

## Integration Points

- Board/module initialization creates the ESPI object and calls `t1_espi_init()` with the selected MAC type.
- The adapter slow interrupt path calls ESPI interrupt helpers.
- `cxgb2.c` includes ESPI counters in ethtool statistics when an ESPI object exists.
- `sge.c` calls monitor helpers from T2 workaround timers to detect stuck egress packets.
- MAC-specific ESPI setup must align with `pm3393.c` and other MAC implementations' expectations.

## Risks

The file contains several hardware errata paths: T1B ESPI interrupts are masked due to an un-clearable false interrupt issue, IXF1010 has a T1B port-count restriction, and T2 needs TRICN programming. Monitor reads mutate `A_ESPI_MISC_CONTROL` and therefore must be serialized by the ESPI lock. `tricn_write()` returns a busy value rather than a conventional negative errno, and `tricn_init()` does not check every write result.

## Test/Build Signals

Build signals include matching `espi.h` prototypes and register bit macros from `regs.h`. Runtime signals include successful `t1_espi_init()` for PM3393/VSC7321/IXF1010 boards, no ESPI interrupt storm on T1B, ethtool ESPI counters changing on injected errors, valid monitor reads for T2/T204 workaround code, and link traffic flowing after MAC-specific calendar/watermark setup.
