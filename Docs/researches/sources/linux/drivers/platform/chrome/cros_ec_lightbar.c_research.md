# Research: sources/linux/drivers/platform/chrome/cros_ec_lightbar.c

## Purpose
This file exposes Chromebook Pixel-style Chrome EC lightbar controls to user space through a sysfs attribute group under the EC class device.

## Important APIs/Data Structures
Global state tracks access throttle interval, userspace-control mode, manual suspend support, and lightbar version. `alloc_lightbar_cmd_msg()` builds EC command messages. Sysfs attributes include `interval_msec`, `num_segments`, `version`, `brightness`, `led_rgb`, `sequence`, `program`, and `userspace_control`.

## Control Flow
Probe only proceeds for the main `cros_ec` instance, checks lightbar version support, asks the EC for manual suspend control, and creates the `lightbar` sysfs group. Attribute handlers parse user input, throttle access with `lb_throttle()`, send EC lightbar commands, and return status. Program writes are size-limited and chunked for version 3+ devices. Suspend/resume sends lightbar suspend/resume commands unless userspace has taken control or manual suspend is unsupported.

## Dependencies
The driver depends on Chrome EC command/protocol helpers, platform child data, sysfs, scheduler timing, parsing helpers, and PM callbacks.

## Integration Points
It binds to platform id `cros-ec-lightbar` under `cros-ec-dev`. It communicates with EC firmware through `EC_CMD_LIGHTBAR_CMD` and presents controls through the EC class device kobject.

## Risks
Lightbar state variables are global, so multiple EC instances with lightbars would share throttle/control/version state. Sysfs command writes allow direct device control and must stay throttled to avoid EC overload. Program size handling depends on EC-reported `max_request` and protocol version behavior.

## Test/Build Signals
Build is controlled by `CONFIG_CROS_EC_LIGHTBAR`. Runtime tests should verify lightbar detection, sysfs group creation/removal, command throttling, RGB/brightness/sequence/program writes, and suspend/resume behavior with and without userspace control.
