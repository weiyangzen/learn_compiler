# Research: sources/linux/tools/leds/get_led_device_info.sh

## Purpose
This shell utility inspects a Linux LED class device under sysfs and validates the device name against LED color/function definitions. It prints hardware-identifying information first, then checks whether the LED class device name follows the expected colon-delimited `devicename:color:function` style and whether color/function tokens are declared in `include/dt-bindings/leds/common.h` or a caller-supplied definition file.

## Important APIs/Data Structures
- Command line contract: `get_led_device_info.sh LED_CDEV_PATH [LED_COMMON_DEFS_PATH]`.
- `led_common_defs_path` defaults to `include/dt-bindings/leds/common.h`, resolved by walking upward from the script path when only the LED path is supplied.
- Runtime variables collect sysfs identity: `bus`, `usb_subdev`, `input_node`, `driver`, `wifi_phy`, `idVendor`, `idProduct`, `manufacturer`, and `product`.
- `print_msg_ok()` and `print_msg_failed()` centralize validation output formatting.
- LED name tokens are split with `awk -F:` and `cut`; one section fails, two sections mean `color:function`, and three sections mean `devicename:color:function`.

## Control Flow
1. Validate argument count and resolve the LED common definitions header.
2. Normalize the LED class device path by dropping a trailing slash and require a readable `brightness` file.
3. Infer the device bus from `device/subsystem`, with special handling for input devices backed by USB.
4. For USB devices, walk to the USB device/interface, read VID/PID/manufacturer/product, infer driver, and optionally infer Wi-Fi PHY from `ieee80211`.
5. For input devices, read the associated input node name and driver description; for OF-backed devices, interpret `compatible` values such as `gpio-leds` and `pwm-leds`.
6. Print hardware details, then validate `devicename`, `color`, and `function` tokens against expected device names and definition-file matches.

## Dependencies
- Sysfs LED class layout under `/sys/class/leds` or a passed equivalent path.
- Standard POSIX tools: `dirname`, `realpath`, `awk`, `sed`, `readlink`, `grep`, `cut`, `ls`, `cat`, `tr`, and shell builtins.
- LED binding definitions formatted as C macros containing color names like `_RED` and function string literals.

## Integration Points
- Integrates with the kernel LED subsystem through sysfs LED class devices.
- Uses device-tree binding definitions as the source of truth for valid LED colors/functions.
- Useful for maintainers validating naming conventions for LED drivers and device descriptions.

## Risks
- Many variable expansions are unquoted (`$led_defs_path`, `cd $led_cdev_path/...`), so paths containing whitespace or glob characters can misbehave.
- `grep`-based definition matching is approximate and can match unintended lines if the header format changes.
- USB and input sysfs traversal assumes specific symlink shapes and may fail on unusual topology.
- OF `compatible` content can contain NUL-separated strings, while shell command substitution treats it as plain text.
- The script exits with failure for unknown but potentially valid device types, so it may need updates as LED providers evolve.

## Test/Build Signals
- No compile step; validation is by executing the script against real or fixture sysfs trees.
- Expected failure signals include missing definition file, missing `brightness`, no colon delimiter, unknown device type, and missing color/function definition.
- A positive run prints `[ OK ]` for recognized color/function tokens and matching expected device names.
