# Research: sources/linux/drivers/firmware/xilinx/zynqmp-debug.c

## Purpose
This file implements a debugfs interface for manually invoking selected ZynqMP PM firmware APIs. Users write an API name or numeric ID plus arguments to a debugfs file and read formatted results back from an internal buffer.

## Important APIs and Data Structures
- `struct pm_api_info` maps firmware API IDs to string names and name lengths.
- `pm_api_list[]` enumerates supported debug commands such as power, reset, pinctrl, clock, ioctl, chip ID, and query-data calls.
- `debugfs_buf` is a page-sized global response buffer used by both write-side formatting and read-side output.
- `get_pm_api_id()` resolves a user token by case-insensitive API name prefix or decimal numeric ID.
- `process_api_request()` dispatches the resolved PM API to the corresponding `zynqmp_pm_*()` helper and formats selected return values.
- `zynqmp_pm_api_debugfs_init()` and `zynqmp_pm_api_debugfs_exit()` create and remove `/sys/kernel/debug/zynqmp-firmware/pm`.

## Control Flow
Opening the debugfs file uses simple file operations. A write validates offset and length, copies the userspace buffer with NUL termination, parses the first space-separated token as the API selector, parses up to five numeric arguments with `kstrtou64()`, then calls `process_api_request()`. If the firmware call succeeds and has printable return data, `process_api_request()` writes text into `debugfs_buf`. Reads return the current `debugfs_buf` contents through `simple_read_from_buffer()`.

## Dependencies
- Debugfs, uaccess, slab allocation, and module infrastructure.
- ZynqMP firmware APIs and constants from `<linux/firmware/xlnx-zynqmp.h>`.
- The corresponding header `zynqmp-debug.h` exposes init/exit hooks or stubs depending on configuration.

## Integration Points
- The core ZynqMP firmware driver calls the init/exit helpers when `CONFIG_ZYNQMP_FIRMWARE_DEBUG` is reachable.
- Firmware developers and platform bring-up workflows can issue PM API calls without writing a dedicated kernel client.
- The supported API list intentionally covers common power management, clock, reset, pinctrl, ioctl, and query-data paths.

## Risks
- The interface can mutate power, reset, clock, and pinctrl state from debugfs, so it is appropriate only for debug builds and privileged users.
- `debugfs_buf` is global and not protected by a lock; concurrent writes/readers can race and observe mixed or stale output.
- Name matching uses `strncasecmp()` against stored name length, so tokens with a valid API name prefix followed by extra text may still match.
- Invalid numeric arguments parse as zero, which can silently turn malformed input into a meaningful firmware call with zero-valued arguments.

## Test/Build Signals
- Build requires `CONFIG_ZYNQMP_FIRMWARE_DEBUG` and `DEBUG_FS`.
- Runtime smoke tests include presence of `/sys/kernel/debug/zynqmp-firmware/pm`, `PM_GET_API_VERSION` writes producing a readable version string, and invalid commands returning `-EINVAL`.
- Concurrency and permission behavior should be considered debug-only; production tests should normally verify the option is disabled.
