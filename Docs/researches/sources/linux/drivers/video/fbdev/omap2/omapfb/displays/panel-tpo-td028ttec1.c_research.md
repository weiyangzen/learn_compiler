# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/panel-tpo-td028ttec1.c

## Purpose
This file implements an SPI command driver for the Toppoly TD028TTEC1 LCD panel used with an OMAP DSS DPI video source. It registers a fixed 480x640 DPI panel and sends the JBT controller initialization and shutdown register sequence over 9-bit SPI.

## Important APIs/Data Structures
- `struct panel_drv_data` stores the embedded DSS display object, upstream DPI source, data line count, current video timings, and SPI device pointer.
- `td028ttec1_panel_timings` defines the fixed 480x640 mode, pixel clock, porches, sync polarity, data edge, and DE polarity.
- `jbt_ret_write_0()`, `jbt_reg_write_1()`, and `jbt_reg_write_2()` encode JBT command/data transfers as 9-bit SPI words using `JBT_COMMAND` and `JBT_DATA`.
- `enum jbt_register` names the panel controller registers used by the initialization and power-down sequences.
- `td028ttec1_ops` implements the OMAP DSS display callbacks for DPI connect, enable, disable, and timing access.

## Control Flow
Probe rejects non-DT devices, configures the SPI controller for 9 bits per word and `SPI_MODE_3`, allocates driver state, finds the upstream DSS source from the first DT endpoint, copies the fixed timing table, initializes `dssdev`, and registers it with OMAP DSS. Failure after source lookup releases the upstream DSS device reference.

Connect and disconnect only proxy to `in->ops.dpi->connect()` and `disconnect()` after checking the current DSS connection state. Enable verifies that the display is connected and not already active, configures data lines if provided, sets DPI timings, enables the upstream DPI source, then sends three command-zero synchronizing writes followed by the full JBT power, display mode, booster, voltage, gamma, clock, blanking, and display-on sequence. On transfer errors it returns `-EIO`. Disable sends display-off, output-control, sleep-in, and power-off commands before disabling DPI and marking the DSS display disabled.

Timing setters keep `ddata->videomode` and `dssdev->panel.timings` in sync and forward timing changes to the upstream DPI source. Timing checks are delegated to the upstream DPI source.

## Dependencies
- Linux SPI, delay, module APIs, and OMAP DSS public types from `<video/omapfb_dss.h>`.
- Device-tree graph endpoint lookup through `omapdss_of_find_source_for_first_ep()`.
- Upstream DPI source callbacks for transport connection, timing validation, timing programming, and output enable/disable.

## Integration Points
- Registered as an SPI driver named `panel-tpo-td028ttec1`.
- Matches OF compatibles `omapdss,tpo,td028ttec1` and legacy `omapdss,toppoly,td028ttec1`; also exposes SPI IDs for older matching.
- Exposes the panel to fbdev/OMAP DSS clients via `omapdss_register_display()`.
- Uses `omap_dss_put_device()` on probe failure and remove to balance source lookup references.

## Risks
- The initialization sequence ORs all write return values together, so it can report failure but cannot identify which specific register write failed.
- `data_lines` is present but never populated from DT in this file, so `dssdev->phy.dpi.data_lines` may remain zero unless supplied by other integration code.
- The SPI transmit buffers are `u16` arrays cast to `u8 *`; correctness depends on SPI controller handling of 9-bit words and host byte order expectations.
- Disable does not check SPI transfer failures and still disables the DPI source and marks the display disabled.

## Test and Build Signals
- Build validation requires SPI and OMAP fbdev DSS display support with this panel included in the display drivers.
- Probe success is visible through successful `spi_setup()`, endpoint source lookup, and `omapdss_register_display()`.
- Runtime testing should cover DT matching, DPI source connection, panel enable from cold state, repeated enable/disable, and timing checks through the upstream DPI implementation.
