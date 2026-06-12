# Research: sources/linux/drivers/staging/media/ipu3/ipu3-css.h

## Purpose

`ipu3-css.h` defines the public CSS driver interface and the core in-memory state for IPU3 CSS pipes, queues, buffers, formats, auxiliary frames, parameter pools, and firmware mappings. It is the shared contract between the CSS implementation and higher-level driver code.

## Important APIs/Data Structures

- Queue constants define input, parameter, output, viewfinder, and 3A statistics queues.
- Rectangle constants define effective input, BDS output, DVS envelope, and GDC output geometry.
- `enum imgu_css_pipe_id` identifies preview, copy, video, capture, YUVPP, and accelerator pipe types.
- `enum imgu_css_buffer_state` tracks host buffer lifecycle: new, queued, done, failed.
- `struct imgu_css_buffer` stores a queued buffer's DMA address, queue ID, state, list node, firmware queue position, and pipe.
- `struct imgu_css_format` maps V4L2 formats to firmware ABI format details.
- `struct imgu_css_queue` stores a V4L2 format or metadata format, selected CSS format, padded width, and queued buffers.
- `struct imgu_css_pipe` owns per-pipe queues, geometry, spinlock, firmware-visible stage maps, binary parameter maps, auxiliary frames, parameter pools, and ABI buffer maps.
- `struct imgu_css` owns device/register/firmware context, firmware binary maps, streaming state, pipe array, SP group map, and enabled pipe bitmap.

## Control Flow

The header itself has no runtime flow, but its APIs define the CSS lifecycle: initialize, try/set formats, queue buffers, start streaming, dequeue completions, acknowledge interrupts, stop streaming, and cleanup. Inline helpers expose buffer state and initialize a client-provided `struct imgu_css_buffer`.

## Dependencies

The header includes V4L2 types, kernel integer types, `ipu3-abi.h` for firmware ABI structures, and `ipu3-css-pool.h` for `struct imgu_css_map` and parameter pools.

## Integration Points

`ipu3-css.c` implements the functions declared here. `ipu3-css-params.c` reads `struct imgu_css_pipe` geometry, queues, selected binary indices, and auxiliary frame state when building parameters. `ipu3-dmamap.c` fills `struct imgu_css_map` instances embedded throughout these structures.

Higher-level media driver code uses this header to create CSS buffers, negotiate formats, start/stop the CSS engine, and handle completed buffers.

## Risks

Many structure fields are shared across hardware, firmware ABI setup, and interrupt context. Queue lists are protected by `qlock`, but other pipe fields are assumed stable across streaming. Changing constants such as queue indexes, rectangle indexes, or auxiliary frame counts would require matching firmware ABI and implementation changes.

`struct imgu_css_pipe` allocates maps for all pipe IDs and stages, which is simple but memory-heavy. ABI structure sizes and array dimensions must stay synchronized with firmware definitions.

## Test/Build Signals

Compile success across CSS, parameter, pool, and DMA map sources verifies the header contract. Runtime signals include stable buffer state transitions through `imgu_css_buf_init()`, queue/dequeue completion, and clean lifecycle behavior for all public functions declared in this header.
