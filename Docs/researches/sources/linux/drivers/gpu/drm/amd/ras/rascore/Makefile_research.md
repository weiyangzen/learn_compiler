# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/Makefile

## Purpose

This makefile defines the generic rascore object list for AMDGPU RAS. Rascore contains the reusable RAS lifecycle, MP1, ACA, EEPROM, UMC, command, GFX, process, NBIO, log-ring, CPER, PSP, and firmware EEPROM logic used by the AMDGPU manager layer.

## Important APIs/Data Structures

- `RAS_CORE_FILES` lists rascore objects such as `ras_core.o`, `ras_mp1.o`, `ras_aca.o`, `ras_aca_v1_0.o`, `ras_eeprom.o`, `ras_umc.o`, `ras_cmd.o`, `ras_process.o`, `ras_nbio.o`, `ras_log_ring.o`, `ras_cper.o`, `ras_psp.o`, and `ras_eeprom_fw.o`.
- `RAS_CORE` prefixes each object with `$(AMD_GPU_RAS_PATH)/rascore/`.
- `AMD_GPU_RAS_FILES += $(RAS_CORE)` exports these objects to the parent build.

## Control Flow

- The parent RAS makefile includes this file during Kbuild evaluation.
- The object list is expanded and appended to `AMD_GPU_RAS_FILES` so the AMDGPU build links generic rascore support.

## Dependencies

- Requires `AMD_GPU_RAS_PATH` from the parent make context.
- Rascore sources depend on the platform abstraction provided by `ras_sys.h` from the selected manager include path.
- Manager code must provide system-function callbacks and hardware-specific backends for rascore to operate.

## Integration Points

- Paired with `ras_mgr/Makefile`; rascore supplies generic logic while ras_mgr supplies AMDGPU glue.
- Adding a new generic RAS subsystem source requires adding the object here.
- Build include paths from the parent RAS makefile allow rascore and manager headers to see each other.

## Risks

- Missing objects can cause unresolved symbols for generic `ras_*` APIs only in configurations that use the affected feature.
- Including rascore without a compatible `ras_sys.h` platform layer breaks compilation.
- Object list drift between headers and implementations can hide until link time.

## Test/Build Signals

- Build signal: all listed rascore objects compile and link with manager objects into AMDGPU.
- Failure signal: unresolved `ras_core_*`, `ras_cmd_*`, `ras_aca_*`, or related symbols indicate a stale or incomplete object list.
