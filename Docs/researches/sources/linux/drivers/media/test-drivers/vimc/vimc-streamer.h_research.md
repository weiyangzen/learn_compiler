# Research: sources/linux/drivers/media/test-drivers/vimc/vimc-streamer.h

## Purpose
`vimc-streamer.h` declares the VIMC streaming state object and start/stop API used by capture nodes to drive a media pipeline.

## Important APIs and Data Structures
`VIMC_STREAMER_PIPELINE_MAX_SIZE` limits the discovered pipeline length to sixteen entities. `struct vimc_stream` contains a `media_pipeline`, an array of `vimc_ent_device` pointers ordered from capture sink toward source, the pipeline size, and the streamer kthread pointer. `vimc_streamer_s_stream()` starts or stops streaming.

## Control Flow
Capture devices embed a `vimc_stream`. On stream-on they pass the stream object and capture entity to `vimc_streamer_s_stream()`, which initializes the pipeline and starts the thread. On streamoff they call the same function with `enable` false to stop the thread and terminate subdev streaming.

## Dependencies
The header includes `media/media-device.h` and `vimc-common.h`, so it depends on media pipeline definitions and the shared VIMC entity abstraction.

## Integration Points
`vimc-capture.c` owns `struct vimc_stream` instances. `vimc-streamer.c` implements the API, and all entity implementations participate through `vimc_ent_device.process_frame` callbacks.

## Risks
The fixed pipeline array means longer future topologies require a constant update. The header exposes the kthread pointer and pipeline array to users of the struct, so misuse outside the streamer implementation could corrupt stream state.

## Test and Build Signals
Build signals include successful inclusion from capture and streamer files. Runtime signals are successful stream-on/streamoff cycles, no stale `kthread` pointer after stop, and correct pipeline size for each capture route.
