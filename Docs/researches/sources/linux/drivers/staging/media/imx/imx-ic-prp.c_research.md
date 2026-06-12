# Research: sources/linux/drivers/staging/media/imx/imx-ic-prp.c

## Purpose
`imx-ic-prp.c` implements the i.MX Image Converter PRP routing subdevice. It validates links from CSI or VDIC into PRP and out to PRPENC/PRPVF tasks, mirrors media-bus formats, and selects the IC source mux when streaming starts.

## Important APIs/data structures
- `struct prp_priv` stores pads, mutex, source/sink subdev pointers, CSI ID, active mbus format, frame interval, and stream count.
- `imx_ic_prp_ops` exports the task operation table consumed by `imx-ic-common.c`.
- Pad ops implement mbus code enumeration, get/set format, frame interval get/set, and link validation.
- Entity ops implement `prp_link_setup()`; video ops implement `prp_s_stream()`.

## Control flow
Task init allocates private state, initializes one sink and two source pads, and registers pads on the media entity. Link setup enforces a single upstream source and at most one downstream entity per output pad; it rejects VDIC-to-PRPENC combinations. Link validation uses default V4L2 validation, locates the CSI in the pipeline when needed, records CSI ID, and enforces that VDIC sources do not feed PRPENC. Format setting aligns and validates sink formats against IPU YUV/RGB formats; source pads mirror the sink. Streaming checks that a source and at least one sink are linked, starts only on transition from zero streams, programs `ipu_set_ic_src_mux()` according to CSI/VDIC source, and forwards stream state upstream.

## Dependencies
The file depends on V4L2 subdev/media APIs, i.MX media helpers for format enumeration, colorimetry, default state, pipeline lookup, group IDs, and IPU helper `ipu_set_ic_src_mux()`.

## Integration points
`imx-ic-common.c` registers this implementation for `IMX_MEDIA_GRP_ID_IPU_IC_PRP`. Downstream PRPENC/PRPVF subdevices and upstream CSI/VDIC entities connect through media-controller links. It does not capture frames directly; it routes and configures the IC source for downstream tasks.

## Risks
Stream counting must remain balanced across multiple downstream users. Link constraints are topology-specific; relaxing them can create unsupported VDIC/PRPENC routes. Format propagation is intentionally simple and source pads mirror sink format, so downstream scaling/rotation must be handled by later subdevices.

## Test/build signals
Build requires i.MX media and IPUv3 helpers. Runtime signals include media graph links validating correctly for CSI and VDIC topologies, PRP source mux selection matching CSI ID, `s_stream` propagation upstream, and `-EPIPE` on incomplete links.
