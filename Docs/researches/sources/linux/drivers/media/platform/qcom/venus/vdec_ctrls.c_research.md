# Research: sources/linux/drivers/media/platform/qcom/venus/vdec_ctrls.c

## Purpose
`vdec_ctrls.c` creates and services V4L2 controls for Venus decoder instances. It stores requested decoder profile, level, display delay, deblock, and conceal-color settings and provides volatile values for firmware-derived profile/level and minimum capture buffers.

## Important APIs/Data Structures
The exported API is `vdec_ctrl_init(struct venus_inst *inst)`. The control ops table `vdec_ctrl_ops` provides `.s_ctrl = vdec_op_s_ctrl` and `.g_volatile_ctrl = vdec_op_g_volatile_ctrl`. Control values are stored in `inst->controls.dec`, a decoder-specific control substructure.

Controls include MPEG4/H.264/VP8/VP9 profile and level menus, MPEG4 post-loop deblock filter, `V4L2_CID_MIN_BUFFERS_FOR_CAPTURE`, display delay, display-delay enable, and decoder conceal color.

## Control Flow
`vdec_ctrl_init()` initializes a V4L2 control handler, creates menu and standard controls, marks profile/level and min-capture controls volatile where firmware can update them, checks handler errors, and returns success or cleans up on failure.

`vdec_op_s_ctrl()` handles user-set controls by copying values into `inst->controls.dec`. `vdec_op_g_volatile_ctrl()` refreshes profile/level through `venus_helper_get_profile_level()` when possible, reads minimum capture buffers through `venus_helper_get_bufreq()`, and returns cached values for other volatile controls.

## Dependencies
The file depends on Linux types, V4L2 controls, `core.h` for instance/control state, `helpers.h` for profile-level and buffer-requirement queries, and `vdec.h` for the exported prototype.

## Integration Points
`vdec_open()` calls `vdec_ctrl_init()` for every decoder instance. `vdec_set_properties()` later translates stored control values into HFI decoder properties such as post-loop deblock, output order, and conceal color. Userspace sees the controls through the V4L2 file handle associated with the instance.

## Risks
Control masks must match the codecs and profiles actually supported by HFI capabilities; overly broad menus can expose unsupported settings. Volatile profile/level reads rely on firmware/helper success and otherwise return cached defaults. `V4L2_CID_MPEG_VIDEO_DEC_CONCEAL_COLOR` stores a 48-bit value in a signed 64-bit control, so packing into HFI fields must remain consistent with `vdec_set_properties()`.

## Test/Build Signals
Build signals include successful control-handler linkage with `vdec.c`. Runtime signals include visible controls through V4L2 query APIs, successful decoder open, correct volatile min-capture-buffer values after format/session setup, and HFI property programming reflecting user-set display delay, deblock, and conceal color.
