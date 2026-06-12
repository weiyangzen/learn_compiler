# Research: sources/linux/drivers/accel/ivpu/ivpu_fw.c

## Purpose
Handles IVPU firmware selection, compatibility validation, memory planning, runtime image loading, workaround derivation from firmware version, and boot-parameter population for cold and warm boots.

## Important APIs/Data Structures
- Firmware acquisition: `ivpu_fw_request`.
- Validation helpers: `ivpu_fw_check_api`, `ivpu_fw_check_api_ver_lt`, and `ivpu_is_within_range`.
- Parse/configure helpers: `ivpu_fw_sched_mode_select`, `ivpu_preemption_config_parse`, `ivpu_fw_parse`, and `ivpu_fw_init_wa`.
- Memory lifecycle: `ivpu_fw_mem_init`, `ivpu_fw_mem_fini`, `ivpu_fw_init`, `ivpu_fw_fini`, and `ivpu_fw_load`.
- Boot parameter logic: `ivpu_fw_boot_params_print` and `ivpu_fw_boot_params_setup`.

## Control Flow
The firmware lifecycle is explicit:
1. `ivpu_fw_request` chooses a firmware name from module override or hardware-generation defaults.
2. `ivpu_fw_parse` validates file size, header version, API compatibility, runtime/boot/version addresses, image bounds, entry point, read-only region, scheduler mode, and preemption sizing.
3. `ivpu_fw_mem_init` allocates runtime BOs, log buffers, and optional SHAVE NN memory, and marks read-only pages in the global MMU context.
4. `ivpu_fw_load` zeros the load gap, copies the runtime image, optionally clears the rest of runtime memory, and flushes WC writes.
5. `ivpu_fw_boot_params_setup` either updates a warm-boot subset or rebuilds the full cold-boot parameter block using hardware ranges, IPC shared memory, telemetry, trace config, PLL limits, and workarounds.

## Dependencies
- Relies on firmware loader APIs, GEM BO allocation, MMU helpers, hardware range metadata, PM/time helpers, and boot/JSM firmware ABI headers.

## Integration Points
- `ivpu_drv.c` calls `ivpu_fw_init`, `ivpu_fw_boot_params_setup`, and `ivpu_fw_fini`.
- `ivpu_debugfs.c` exposes and mutates fields like trace level and DVFS mode that feed into boot params.
- GEM and MMU layers back the firmware runtime, version, log, and boot-parameter buffers.

## Risks
- Firmware headers are a trust boundary; a parse mistake can lead to invalid MMU mappings or buffer writes.
- Warm-boot handling updates only a subset of fields, so stale boot-param state is a possible regression vector.
- Scheduler-mode and preemption configuration depend on firmware API version thresholds, making compatibility logic subtle.

## Test/Build Signals
- Build signal is broad due to cross-module use.
- Runtime signals include successful firmware request, parse, load, cold/warm boot parameter setup, and correct scheduler mode selection.
