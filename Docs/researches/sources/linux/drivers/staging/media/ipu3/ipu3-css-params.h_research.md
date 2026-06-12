# Research: sources/linux/drivers/staging/media/ipu3/ipu3-css-params.h

## Purpose

`ipu3-css-params.h` declares the small public interface from the CSS parameter-calculation module. It lets the CSS core request accelerator, VMEM0, DMEM0, and GDC-table configuration without exposing the many local helper structures and algorithms in `ipu3-css-params.c`.

## Important APIs/Data Structures

- `imgu_css_cfg_acc()` builds a complete `struct imgu_abi_acc_param` for a pipe, merging `struct ipu3_uapi_acc_param` with previous ABI state according to `struct ipu3_uapi_flags`.
- `imgu_css_cfg_vmem0()` fills ISP VMEM0 late-binding parameters in a firmware parameter memory block.
- `imgu_css_cfg_dmem0()` fills ISP DMEM0 late-binding parameters in a firmware parameter memory block.
- `imgu_css_cfg_gdc_table()` writes a generated `struct imgu_abi_gdc_warp_param` table for the configured GDC input/output and DVS envelope.

The header forward-uses types declared elsewhere: `struct imgu_css`, `struct ipu3_uapi_flags`, `struct imgu_abi_acc_param`, `struct ipu3_uapi_acc_param`, `struct ipu3_uapi_params`, and `struct imgu_abi_gdc_warp_param`.

## Control Flow

The header itself has no executable control flow. Its declarations support the parameter-submission flow in which `ipu3-css.c` allocates or reuses DMA-backed parameter pool entries, calls these functions to populate them, then queues the parameter-set descriptor to firmware.

## Dependencies

The header intentionally does not include the full ABI or UAPI headers; it relies on including translation units to have compatible declarations available. Its include guard is `__IPU3_PARAMS_H`.

## Integration Points

`ipu3-css.c` includes this header and calls all four declared functions during streaming setup and parameter updates. `ipu3-css-params.c` includes the same header to keep implementation signatures aligned with consumers.

## Risks

Because this header declares pointer parameters to structures from other headers without local forward declarations, include ordering matters. Any prototype change must stay synchronized with `ipu3-css-params.c` and all CSS core call sites. The header also exposes raw `void *` VMEM/DMEM buffers, so callers must pass memory blocks sized and laid out according to the selected firmware binary.

## Test/Build Signals

Compile success of `ipu3-css.c` and `ipu3-css-params.c` is the primary signal for this header. Runtime signals are indirect: default parameter initialization and later userspace parameter updates should complete without `-EPROTO`, `-EINVAL`, or firmware parameter queue failures.
