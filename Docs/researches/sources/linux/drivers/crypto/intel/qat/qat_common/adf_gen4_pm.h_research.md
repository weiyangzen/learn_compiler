# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_pm.h

## Purpose
This header defines generation-4 PM register offsets, bitfields, policy constants, and public PM helper declarations.

## Important APIs/Data Structures
- Host-message enum `enum qat_pm_host_msg` with `PM_NO_CHANGE` and `PM_SET_MIN`.
- Register offsets such as `ADF_GEN4_PM_HOST_MSG`, `ADF_GEN4_PM_STATUS`, and `ADF_GEN4_PM_INTERRUPT`.
- Error-source and interrupt bit definitions, PM state/status masks, and per-field masks used by debugfs reporting.
- Function declarations: `adf_gen4_enable_pm()`, `adf_gen4_handle_pm_interrupt()`, and debugfs hook `adf_gen4_init_dev_pm_data()` under `CONFIG_DEBUG_FS`.

## Control Flow
The header is declarative. The only build-time control flow is the `CONFIG_DEBUG_FS` fallback inline stub for `adf_gen4_init_dev_pm_data()`.

## Dependencies
It uses `linux/bits.h` and a forward declaration for `struct adf_accel_dev`.

## Integration Points
The constants are used by both runtime PM interrupt handling and PM debugfs reporting. The declared APIs connect PM hardware support to bring-up and interrupt-dispatch code.

## Risks
The many bit masks here must stay aligned with both hardware semantics and the debugfs parser tables in `adf_gen4_pm_debugfs.c`; divergence would lead to misleading PM status reporting or bad interrupt handling.

## Test/Build Signals
The shared masks and offsets are a strong build-time contract across multiple PM files. Runtime evidence includes correct PM interrupt decoding and coherent debugfs PM status output.
