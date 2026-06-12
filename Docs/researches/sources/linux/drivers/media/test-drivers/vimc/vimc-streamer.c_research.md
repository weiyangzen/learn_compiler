# Research: sources/linux/drivers/media/test-drivers/vimc/vimc-streamer.c

## Purpose
`vimc-streamer.c` orchestrates frame flow through a selected VIMC media pipeline. It discovers the upstream chain from a capture entity, starts subdev streaming, runs a kernel thread, and repeatedly invokes each entity's `process_frame` callback from source to sink.

## Important APIs and Data Structures
The public API is `vimc_streamer_s_stream()`. Internal helpers include `vimc_get_source_entity()`, `vimc_streamer_pipeline_init()`, `vimc_streamer_pipeline_terminate()`, `vimc_streamer_get_sensor()`, and `vimc_streamer_thread()`. It operates on `struct vimc_stream`, `struct vimc_ent_device`, and `struct vimc_sensor_device`.

## Control Flow
On stream start, the streamer walks upstream from the capture entity through first sink-pad links, stores each entity in `ved_pipeline`, and calls `s_stream(1)` on subdevs. It then starts a kthread. The thread gets the sensor timing if present, iterates the pipeline in reverse order so the source produces a frame first, passes each returned frame pointer to the next entity, and sleeps for the configured frame interval. On stop, the thread is stopped and subdevs are shut down in reverse stored order.

## Dependencies
The file depends on freezer and kthread APIs, media graph helpers, V4L2 subdev calls, and VIMC common/streamer headers.

## Integration Points
Capture stream-on and streamoff call `vimc_streamer_s_stream()`. Each VIMC entity type must provide a valid `process_frame` callback for pipeline streaming. Sensor timing directly influences thread sleep duration.

## Risks
Pipeline discovery uses the first remote source found on sink pads, so complex multi-input routing is not modeled. `VIMC_STREAMER_PIPELINE_MAX_SIZE` caps pipelines at sixteen entities. If a process callback returns null or an error pointer, processing for that frame stops. Timing reads sensor `hw.fps_jiffies` without explicit synchronization.

## Test and Build Signals
Tests should start and stop capture streams on each capture node, validate correct source detection, exercise mutable scaler input links, check behavior with no queued buffers, and verify subdev `s_stream` calls are balanced during errors and streamoff.
