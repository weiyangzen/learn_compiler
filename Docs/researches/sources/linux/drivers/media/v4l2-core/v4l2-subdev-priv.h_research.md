# Research: sources/linux/drivers/media/v4l2-core/v4l2-subdev-priv.h

## Purpose
This private header declares internal V4L2 subdevice privacy LED helpers shared within the V4L2 core implementation. It is not a general public API header; it keeps privacy LED acquisition/release declarations close to the implementation while avoiding duplicate prototypes.

## Important APIs/Data Structures
The file declares `v4l2_subdev_get_privacy_led(struct v4l2_subdev *sd)` and `v4l2_subdev_put_privacy_led(struct v4l2_subdev *sd)`. Both operate on `struct v4l2_subdev`, whose full definition comes from public V4L2 subdevice headers included by users of this private header.

## Control Flow
There is no executable control flow in the header. Inclusion gives `v4l2-subdev.c` access to prototypes before it defines and exports the privacy LED helpers. The include guard `_V4L2_SUBDEV_PRIV_H_` prevents duplicate declarations across translation units.

## Dependencies
The header depends on a visible declaration of `struct v4l2_subdev` at include time. Its implementation depends on LED class availability and lives in `v4l2-subdev.c`, but this header only exposes the signatures.

## Integration Points
The header integrates private V4L2 core functionality rather than driver-facing API. It is included by the subdevice core so initialization, cleanup, and streaming paths can coordinate privacy LED ownership.

## Risks
Because this is a private header, expanding its use outside V4L2 core would create an unstable dependency on internal behavior. The misspelled comment word "pivate" is cosmetic only. The helper names are exported in the implementation, but the header placement still signals that callers should prefer higher-level subdevice lifecycle helpers where possible.

## Test/Build Signals
Build validation is straightforward: users must include it only in contexts where `struct v4l2_subdev` is declared. Functional signals are covered by `v4l2-subdev.c` tests or runtime checks that privacy LEDs are acquired, hidden from sysfs control while owned, toggled during streaming, and released on cleanup.
