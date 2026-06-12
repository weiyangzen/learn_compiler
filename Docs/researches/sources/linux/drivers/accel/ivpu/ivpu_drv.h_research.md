# Research: sources/linux/drivers/accel/ivpu/ivpu_drv.h

## Purpose
Defines the IVPU driver's core types, device/file-private state, platform and debug constants, test mode flags, and inline helpers that classify hardware generations and capabilities.

## Important APIs/Data Structures
- Global identifiers: `DRIVER_NAME`, `DRIVER_DESC`, PCI device IDs, hardware generation constants, buttress generation constants, SSID and doorbell limits.
- Debug and logging surface: `IVPU_DBG_*` flags plus `ivpu_err`, `ivpu_warn`, `ivpu_info`, and `ivpu_dbg` macros.
- `struct ivpu_wa_table` stores per-device workarounds such as `disable_clock_relinquish` and `disable_d0i2`.
- `struct ivpu_user_limits` tracks per-UID context and doorbell quotas.
- `struct ivpu_device` is the central driver object holding MMIO mappings, subsystem pointers, global/reserved MMU contexts, object lists, workqueues, counters, and timeout values.
- `struct ivpu_file_priv` is per-open-file state with its own refcount, MMU context, command queues, metric-streamer state, and abort/bound flags.
- Test mode flags like `IVPU_TEST_MODE_FW_TEST`, `IVPU_TEST_MODE_DISABLE_TIMEOUTS`, and `IVPU_TEST_MODE_CLK_RELINQ_DISABLE` influence behavior across the driver.
- Inline helpers classify device IDs into `ivpu_hw_ip_gen()` and `ivpu_hw_btrs_gen()`, and expose convenience predicates like `ivpu_is_fpga()`.

## Control Flow
The header itself does not execute logic beyond small inline selectors, but it shapes most runtime flow:
1. Probe code allocates and fills `struct ivpu_device`.
2. Open paths allocate `struct ivpu_file_priv`.
3. Helpers map PCI IDs to hardware/IP generations, which gate many branches in hardware bring-up.
4. Test and workaround flags alter boot, PM, and firmware behavior across modules.

## Dependencies
- Includes DRM core headers, PCI, xarray, and `uapi/drm/ivpu_accel.h`.
- Includes `ivpu_mmu_context.h` and `ivpu_ipc.h`, showing that MMU and IPC are foundational subcomponents.

## Integration Points
- Nearly every IVPU source file includes this header.
- The generation helpers are used by hardware, firmware, and PM layers to select 37XX, 40XX, 50XX, or 60XX-specific behavior.
- The debug macros are the common observability surface across the driver.

## Risks
- `struct ivpu_device` is large and highly shared, so changes can create broad initialization-order or lifetime bugs.
- The inline generation mapping is central; a wrong PCI ID classification would misroute entire register and boot flows.
- Test mode flags are globally visible and can change behavior in ways that production code does not normally exercise.

## Test/Build Signals
- Strong build signal: many files depend on these types and macros, so API drift is caught quickly at compile time.
- Runtime signals include correct PCI ID classification, stable per-file MMU context management, and expected debug logging behavior.
