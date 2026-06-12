# Research: sources/linux/drivers/media/i2c/s5c73m3/s5c73m3-ctrls.c

## Purpose

This file implements the V4L2 control layer for the S5C73M3 driver. It maps standard V4L2 controls for white balance, exposure, metering, autofocus, ISO, image effects, JPEG quality, scene mode, flicker, stabilization, zoom, WDR, and 3A lock into S5C73M3 ISP commands.

## Important APIs/data structures

- `struct s5c73m3_ctrls` groups related controls and stores the shared `v4l2_ctrl_handler`.
- `s5c73m3_ctrl_ops` provides `.s_ctrl` and `.g_volatile_ctrl`.
- `s5c73m3_get_af_status()` reads `REG_AF_STATUS` and maps firmware status values to `V4L2_AUTO_FOCUS_STATUS_*`.
- Helper functions such as `s5c73m3_set_colorfx()`, `s5c73m3_set_exposure()`, `s5c73m3_set_white_balance()`, `s5c73m3_set_auto_focus()`, and `s5c73m3_set_scene_program()` translate V4L2 enum values into `COMM_*` firmware command values.
- `iso_qmenu[]` and `ev_bias_qmenu[]` define integer menu values for ISO and exposure bias.

## Control flow

`s5c73m3_init_controls()` creates all supported controls, clusters auto/manual groups, marks volatile controls, and attaches the handler to `state->sensor_sd`. When userspace changes a control, `s5c73m3_s_ctrl()` locks `state->lock`, skips hardware writes if the device is powered down, rejects inactive controls, switches on `ctrl->id`, and sends the corresponding ISP command. Volatile autofocus status reads are handled by `s5c73m3_g_volatile_ctrl()` only when powered.

## Dependencies

The file depends on `s5c73m3.h` for state, register, and command definitions, and on exported core functions `s5c73m3_read()` and `s5c73m3_isp_command()`. It also uses the V4L2 controls API, standard V4L2 control IDs and menu helpers, and the driver's debug variable `s5c73m3_dbg`.

## Integration points

- Called from `s5c73m3_probe()` in `s5c73m3-core.c`.
- The created handler is assigned to `state->sensor_sd.ctrl_handler`, so controls belong to the internal sensor subdev rather than the OIF subdev.
- Control changes rely on the core command path and are replayed after power-up by regular control handler setup in the core power/streaming flow.

## Risks

- Controls are ignored while powered down and rely on later restoration, so any missing `v4l2_ctrl_handler_setup()` after power-up can leave hardware out of sync.
- Several mappings are table-driven and assume V4L2 enum ordering, especially scene mode and color effect tables.
- `s5c73m3_g_volatile_ctrl()` checks `V4L2_CID_FOCUS_AUTO` while updating `af_status`; this is unusual for a volatile status path and should be verified against expected V4L2 control semantics.
- Unsupported or inactive controls return errors only when the device is powered and the switch reaches those cases.

## Test/build signals

Build should verify all referenced `COMM_*` constants and helper prototypes from `s5c73m3.h` resolve. Runtime tests should enumerate the controls, verify auto clusters expose/disable manual controls correctly, exercise autofocus start/stop/status, set each image-processing control while powered, and confirm powered-down control changes are applied when the core powers the ISP again.
