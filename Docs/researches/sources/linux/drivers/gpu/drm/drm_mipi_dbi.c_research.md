# Research: sources/linux/drivers/gpu/drm/drm_mipi_dbi.c

## Purpose

`drm_mipi_dbi.c` provides helper code for MIPI Display Bus Interface LCD controllers, especially small MIPI Type C SPI-connected panels. It offers DCS command helpers, framebuffer format conversion and flushing, fixed-mode KMS helper callbacks, power/reset helpers, SPI transfer implementations for Type C option 1 and option 3, and optional debugfs command access.

## Important APIs/Data Structures

Core command APIs include `mipi_dbi_command_read()`, `mipi_dbi_command_buf()`, and `mipi_dbi_command_stackbuf()`. Framebuffer and KMS helpers include `mipi_dbi_buf_copy()`, `drm_mipi_dbi_crtc_helper_mode_valid()`, `drm_mipi_dbi_plane_helper_atomic_check()`, `drm_mipi_dbi_plane_helper_atomic_update()`, `drm_mipi_dbi_crtc_helper_atomic_check()`, `drm_mipi_dbi_crtc_helper_atomic_disable()`, and `drm_mipi_dbi_connector_helper_get_modes()`.

Device setup and power helpers include `drm_mipi_dbi_dev_init()`, `mipi_dbi_hw_reset()`, `mipi_dbi_display_is_on()`, `mipi_dbi_poweron_reset()`, and `mipi_dbi_poweron_conditional_reset()`.

SPI helpers under `CONFIG_SPI` include `mipi_dbi_spi_cmd_max_speed()`, `mipi_dbi_spi_init()`, and `mipi_dbi_spi_transfer()`, plus internal Type C option 1/3 command and read implementations. Debugfs helpers under `CONFIG_DEBUG_FS` expose a `command` file through `mipi_dbi_debugfs_init()`.

The important structures are `struct mipi_dbi`, `struct mipi_dbi_dev`, `struct drm_framebuffer`, `struct drm_rect`, `struct drm_format_conv_state`, KMS plane/CRTC/connector states, `struct spi_device`, and GPIO/regulator/backlight handles embedded in the DBI device.

## Control Flow

Command flow validates whether reads are allowed through `dbi->read_commands`, allocates DMA-safe command/parameter buffers when needed, serializes access with `dbi->cmdlock`, and calls the bus-specific `dbi->command` callback.

Display update flow merges atomic damage, enters the DRM device, converts or copies the framebuffer clip into `dbidev->tx_buf` when required, programs column/page address windows, computes destination byte length from the target pixel format, and sends `MIPI_DCS_WRITE_MEMORY_START`. Full-frame direct source transfer is used only when safe for format, byte order, and D/C mode.

KMS helper flow validates fixed modes, rejects scaling through atomic plane checks, requires a primary plane for enabled CRTCs, updates affected planes, disables backlight or blanks memory on CRTC disable, and disables regulators.

Power flow enables main and I/O regulators, optionally detects an already-on display through `MIPI_DCS_GET_POWER_MODE`, performs GPIO and DCS resets when needed, waits according to reset method, and unwinds regulators on failure.

SPI flow selects Type C option 3 when a D/C GPIO is provided, otherwise option 1 with 9-bit command/data encoding. Option 1 uses real 9 bits-per-word transfers when supported or emulates eight 9-bit words as nine 8-bit bytes. Option 3 toggles the D/C GPIO and uses `mipi_dbi_spi_transfer()` for chunked SPI writes. Reads are limited to supported read commands and use reduced speed.

Debugfs flow parses space-separated hex bytes from writes, treats the first byte as the command and the rest as parameters, sends them to the device, and displays readable DCS command values on reads.

## Dependencies

The file depends on Linux backlight, debugfs, delay, GPIO consumer, regulator, SPI, module, and allocation APIs. DRM dependencies include atomic helpers, damage helper, format conversion helpers, framebuffer/GEM helpers, modes, print/debug, rectangles, fourcc formats, and `drm_mipi_dbi.h`. It also depends on `video/mipi_display.h` for DCS command definitions.

SPI-specific code is compiled only when `CONFIG_SPI` is enabled, and debugfs command access only when `CONFIG_DEBUG_FS` is enabled.

## Integration Points

Tiny panel drivers initialize the transport with `mipi_dbi_spi_init()`, initialize device state with `drm_mipi_dbi_dev_init()`, and use the exported CRTC, plane, connector, power, reset, and debugfs helpers in their DRM driver callbacks. Framebuffer flushing integrates with shadow-plane state and DRM damage tracking.

The helpers integrate with regulator and backlight frameworks for power sequencing, GPIO for reset and D/C signaling, SPI controller capabilities for bits-per-word and maximum transfer size, and GEM framebuffer CPU access for safe conversion/copying.

## Risks

Transport details are the highest risk: 9-bit emulation, byte swapping for RGB565, SPI max transfer chunking, and D/C GPIO sequencing must match controller and SPI-master capabilities. Read support is deliberately constrained; option 1 reads without 9 bpw support return `-EOPNOTSUPP`.

Framebuffer conversion must honor clip dimensions, destination format, imported GEM CPU access, and transmit buffer size. Power sequencing must avoid leaving regulators enabled on reset failure. Debugfs command writes accept raw controller commands and are therefore powerful diagnostic hooks that can disturb panel state.

## Test/Build Signals

Build signals include exported MIPI DBI symbols, conditional compilation with and without `CONFIG_SPI` and `CONFIG_DEBUG_FS`, and module metadata for MIPI DBI support. Runtime tests should cover command reads/writes, RGB565 byte swapping, XRGB8888 conversion to RGB565/RGB888, damage-only updates, full-frame updates, CRTC disable with and without backlight, regulator failure unwinding, option 1 9-bpw and emulated transfers, option 3 D/C GPIO transfers, and debugfs command parsing.
