# Research: sources/linux/drivers/soc/fsl/dpaa2-console.c

## Purpose
Exposes DPAA2 Management Complex and AIOP firmware log buffers as misc character devices: `/dev/dpaa2_mc_console` and `/dev/dpaa2_aiop_console`.

## Important APIs/Data Structures
`struct log_header` describes the firmware circular buffer header. `struct console_data` tracks the MMIO mapping, header, buffer bounds, end-of-data, and read cursor. Two miscdevices use file operations that share generic open/read/close logic.

## Control Flow
Probe obtains the MC firmware base register resource and registers both miscdevices. Open maps the firmware log window, validates the magic word, computes start/end/cursor including wraparound. Read refreshes `last_byte`, copies one or two spans from IO memory into a kernel buffer, then to userspace. Close unmaps and frees state.

## Dependencies
Depends on OF/platform resource discovery, miscdevice registration, MMIO accessors, and userspace copy helpers.

## Integration Points
User-space diagnostics read firmware logs through the two misc devices. The driver derives log physical addresses from MC firmware base registers plus fixed MC/AIOP offsets.

## Risks
Correct operation depends on firmware header format and base-register layout. Read allocates a temporary buffer of requested size after clamping to available bytes. The circular-buffer logic treats `last_byte` wrap flags carefully but assumes firmware writes coherent log metadata.

## Test/Build Signals
With `CONFIG_DPAA2_CONSOLE`, probe should register both misc devices. Reading the devices should return MC/AIOP logs and handle wrapped buffers without repeating or skipping large spans.
