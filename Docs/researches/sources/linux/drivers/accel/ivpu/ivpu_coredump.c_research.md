# Research: sources/linux/drivers/accel/ivpu/ivpu_coredump.c

## Purpose
Implements the devcoredump path for IVPU failures by packaging a textual crash report containing a header, firmware version, and firmware log buffers.

## Important APIs/Data Structures
- `ivpu_dev_coredump(struct ivpu_device *vdev)` is the sole implementation entry point.
- Uses `struct drm_print_iterator` and `drm_coredump_printer()` to format the dump into a memory buffer.
- Computes size from `CRASH_DUMP_HEADERS_SIZE`, `FW_VERSION_HEADER_SIZE`, and the sizes of `mem_log_crit` and `mem_log_verb`.
- Hands the final blob to `dev_coredumpv()`.

## Control Flow
The path is linear:
1. Compute the maximum dump size from fixed headers and firmware log BO sizes.
2. Allocate a `vmalloc` buffer.
3. Format a human-readable header and firmware version into it.
4. Append firmware logs through `ivpu_fw_log_print(vdev, false, &p)`.
5. Publish the resulting buffer as a device coredump.

## Dependencies
- Includes `devcoredump.h`, `firmware.h`, `ivpu_coredump.h`, `ivpu_fw.h`, `ivpu_gem.h`, and `vpu_boot_api.h`.
- Depends on the firmware buffers already existing and being CPU-accessible.

## Integration Points
- Called from failure paths in `ivpu_drv.c` after firmware boot or hardware diagnosis failures.
- Reuses the same firmware logging infrastructure exposed through debugfs.

## Risks
- The dump is text-only and limited to header plus logs; it does not preserve broader device memory state.
- If firmware log BOs are invalid or missing during failure handling, the coredump content may be incomplete.

## Test/Build Signals
- Build signal is conditional on `CONFIG_DEV_COREDUMP`.
- Runtime signal is a produced devcoredump blob containing the expected IVPU header and firmware logs after a forced failure.
