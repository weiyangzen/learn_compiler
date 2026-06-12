# Research: sources/linux/drivers/media/test-drivers/visl/visl.h

## Purpose
`visl.h` is the shared core header for the VISL virtual stateless decoder. It defines global configuration declarations, main device/context structures, codec identifiers, coded-format descriptors, debug helpers, and control lookup prototypes.

## Important APIs/Data Structures
Important constants include `VISL_NAME`, `VISL_M2M_NQUEUES`, and `TPG_STR_BUF_SZ`. `struct visl_ctrls` and `struct visl_ctrl_desc` describe V4L2 control groups. `struct visl_coded_format_desc` describes a coded format, frame-size constraints, required controls, and decoded output formats.

`struct visl_dev` owns V4L2/video/media/mem2mem device state, the device mutex, and optional debugfs blob state. `struct visl_ctx` owns a file handle, control handler, vb2 mutex, per-queue sequence state, active codec and formats, TPG state, stream timing, and text buffer. `enum visl_codec` identifies active codec families. `struct visl_blob` represents a debugfs bitstream blob.

The header declares `visl_find_control_data()`, `visl_find_control()`, and `visl_control_num_elems()`.

## Control Flow
VISL source files share this header to agree on lifetime and state ownership. Core code allocates and initializes `struct visl_dev` and `struct visl_ctx`; video code mutates format/queue/codec fields; decoder code reads codec, controls, queues, and TPG state; debugfs code uses optional blob fields.

## Dependencies
The header depends on debugfs, Linux lists, V4L2 controls/devices, and the V4L2 test pattern generator. Optional fields depend on `CONFIG_MEDIA_CONTROLLER` and `CONFIG_VISL_DEBUGFS`.

## Integration Points
It is included by VISL core, video, decoder, and debugfs modules. Its global module parameter declarations are defined in `visl-core.c`, while format descriptor arrays are defined in `visl-video.c`.

## Risks
Because this header carries shared mutable state, layout changes affect every VISL source file. Optional fields must remain guarded consistently with the implementation. The `frame_dprintk` macro depends on global frame-window parameters and can become expensive if used in hot paths with broad ranges.

## Test/Build Signals
Build signals include successful compilation under configurations with and without media controller/debugfs support. Runtime signals include coherent per-context format state, queue sequence state, and optional debugfs state across open, stream, and release paths.
