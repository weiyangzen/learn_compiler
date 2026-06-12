# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-hdw.c

## Purpose

`pvrusb2-hdw.c` is the core pvrusb2 hardware implementation. It owns device creation, firmware loading, V4L2 subdevice binding, I2C initialization, EEPROM/default setup, control definitions, control commits, low-level FX2 command transport, GPIO/register helpers, streaming requests, firmware dump support, tuner/crop status, and the asynchronous pipeline state machine that moves the device between cold, warm, ready, run, error, and dead states.

## Important APIs and Data Structures

The file builds static control definitions in `control_defs` and dynamically adds cx2341x MPEG controls from `mpeg_ids`. Control callbacks manage scalar fields, dirty flags, frequency state, standard masks, input selection, crop bounds, tuner status, and cx2341x encoder parameters.

Firmware helpers include `pvr2_locate_firmware`, `pvr2_upload_firmware1`, and public `pvr2_upload_firmware2`. USB command transport centers on `pvr2_send_request_ex`, public `pvr2_send_request`, `pvr2_issue_simple_cmd`, `pvr2_write_register`, and `pvr2_read_register`.

Lifecycle APIs include `pvr2_hdw_create`, `pvr2_hdw_initialize`, `pvr2_hdw_destroy`, and `pvr2_hdw_disconnect`. Streaming APIs include `pvr2_hdw_set_streaming`, `pvr2_hdw_set_stream_type`, `pvr2_hdw_get_video_stream`, and state accessors.

The state machine uses `state_eval_pathway_ok`, `state_eval_pipeline_config`, `state_eval_encoder_ok`, `state_eval_encoder_config`, `state_eval_decoder_run`, `state_eval_encoder_run`, and `state_eval_usbstream_run`, scheduled through `workpoll` and timers.

## Control Flow

Creation allocates `struct pvr2_hdw`, initializes timers and waitqueues, computes available inputs from the device descriptor, builds static and cx2341x-derived controls, initializes standard bit names, allocates command buffers and URBs, registers a V4L2 device, assigns a unit number, names the instance, selects altsetting zero, initializes locks, and returns an uninitialized hardware object.

Second-stage initialization takes `big_lock`, installs the state-change callback, and calls setup. Setup checks or uploads FX2 firmware, powers up the device, initializes I2C, resets special demod hardware, loads V4L2 subdevice modules, applies default controls, reads EEPROM/default tuner and standard data, commits setup, creates the video stream, and schedules state evaluation.

Control commit is two phase. `pvr2_hdw_commit_setup` scans dirty controls, marks the pipeline config stale, and schedules work. `pvr2_hdw_commit_execute` runs inside the state machine when the pathway and pipeline are safe; it handles standard side effects, crop/resolution coupling, disruptive-change pausing, cx2341x sample rate updates, stream type changes, GPIO quirks, subdevice updates, dirty-flag clearing, encoder adjustment, and marks the pipeline configured.

Streaming requests set `state_pipeline_req` and wait for state changes. The worker repeatedly evaluates state bits until stable, then derives `master_state`. Timers enforce decoder quiescence, decoder stabilization, encoder quiet time before configuration, and minimum encoder run time.

## Dependencies

The file depends on Linux firmware, USB, V4L2, tuner, timers/workqueues through the private hardware header, cx2341x media helpers, pvrusb2 standard conversion, endian macros, I2C core, EEPROM analysis, encoder helpers, FX2 commands, device attributes, debug tracing, and subdevice update helpers for wm8775, cx2584x, cs53l32a, audio, and video modules.

## Integration Points

`pvrusb2-main.c` and context code create and initialize this hardware layer during USB probe. `pvrusb2-i2c-core.c` is initialized from setup and uses the command transport. `pvrusb2-io.c` supplies the video stream object. V4L2 and sysfs layers use the public hardware APIs for controls, state, streaming, identity, and minor numbers. V4L2 subdevices are loaded through `v4l2_i2c_new_subdev` and updated through `v4l2_device_call_all`.

## Risks

The state machine has many coupled flags and timing requirements. Incorrect changes can deadlock streaming startup, leave the pipeline paused, upload firmware at the wrong time, or start USB streaming before decoder/encoder prerequisites are ready.

Low-level command transport requires `ctl_lock`; `pvr2_send_request_ex` explicitly reports an error when called without it. On non-probe transport failures it renders the device inoperable. Command buffers are fixed at `PVR2_CTL_BUFFSIZE`, so oversize callers fail.

Firmware and hardware quirks are model-sensitive. FX2 firmware upload forces CPU reset and expects device re-enumeration. Encoder firmware upload byte-swaps 32-bit words and runs a specific register/GPIO sequence. Hybrid analog/digital pathway switching uses vendor-specific commands and can affect decoder reset, demod reset, power, and USB streaming commands.

## Test and Build Signals

Build validation must include all dependent pvrusb2 modules and current media/V4L2 APIs. Runtime signals include successful probe and `flag_init_ok`, firmware request/upload logs, I2C adapter registration, subdevice binding, EEPROM analysis, standard/default logs, control commits without tripping the device, state reports moving cold/warm/ready/run as expected, stream stats increasing during capture, and clean disconnect/destroy without pending work, timers, URBs, or I2C adapters.
