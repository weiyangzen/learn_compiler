# Research: sources/linux/drivers/media/test-drivers/visl/visl-dec.h

## Purpose
`visl-dec.h` defines the per-run data model and public decoder callbacks for VISL's virtual decoding path. It is the contract between the core mem2mem driver and `visl-dec.c`.

## Important APIs/Data Structures
The header defines small codec-specific run structs: `visl_fwht_run`, `visl_mpeg2_run`, `visl_vp8_run`, `visl_vp9_run`, `visl_h264_run`, `visl_hevc_run`, and `visl_av1_run`. Each stores pointers to the V4L2 stateless control payloads needed for that codec. `struct visl_run` combines source and destination vb2 buffers with a union of those codec-specific structs.

Declared functions are `visl_dec_start()`, `visl_dec_stop()`, `visl_job_ready()`, and `visl_device_run()`, although the listed implementation file only defines `visl_device_run()`.

## Control Flow
Callers construct or receive a VISL context, queue source/destination buffers, and the mem2mem scheduler eventually invokes `visl_device_run()`. The run structure is populated during execution from current codec state and request controls.

## Dependencies
The header includes V4L2 stateless control definitions and `visl.h`. It depends on vb2/V4L2 buffer types through included VISL and media headers.

## Integration Points
`visl-core.c` uses `visl_device_run()` through `struct v4l2_m2m_ops`. `visl-debugfs.h` includes this header so debugfs tracing can accept `struct visl_run`. Trace and TPG code in `visl-dec.c` uses the run union to access codec-specific controls.

## Risks
The declared but not locally defined start/stop/job-ready functions suggest either historical API residue or definitions outside the listed subset. Any consumer relying on those symbols must verify linkage. The union requires `ctx->current_codec` and populated control pointers to match.

## Test/Build Signals
The header is validated by building VISL core, decoder, and debugfs code together. Useful compile signals are absence of incomplete-type errors for all V4L2 stateless control structs and successful linkage of any declared functions used by the build.
