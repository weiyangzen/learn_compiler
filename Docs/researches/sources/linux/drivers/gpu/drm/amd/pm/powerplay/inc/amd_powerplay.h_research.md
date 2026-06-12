# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/amd_powerplay.h

## Purpose
This is a top-level PowerPlay include aggregator. It does not define new PowerPlay behavior itself; instead it gathers Linux kernel, AMDGPU, display-manager, KGD, CGS, and shared AMD definitions needed by PowerPlay source files.

## Important APIs/Data Structures
- Includes Linux `seq_file`, `types`, and `errno` interfaces.
- Includes `amd_shared.h`, `cgs_common.h`, `dm_pp_interface.h`, `kgd_pp_interface.h`, and `amdgpu.h`.
- The file exports no functions, structs, or enums of its own.

## Control Flow
There is no runtime control flow. Source files include it to make common PowerPlay-facing types and constants available at compile time.

## Dependencies
This header depends on kernel headers and the surrounding AMDGPU driver header stack. It is intentionally broad and can pull in many transitive declarations for display, kernel graphics driver, common graphics services, and the device model.

## Integration Points
For the listed Vega20 subset, `vega20_hwmgr.c` includes this header to access common AMDGPU/PowerPlay types and interfaces used by callback implementations and sensor/display integration. It acts as a compile-time bridge between the PowerPlay backend and the rest of the AMDGPU driver.

## Risks
- Because it is an umbrella include, it can hide the true dependency of a source file on a more specific header.
- Transitive include changes can break files that rely on symbols indirectly provided here.
- Broad includes can increase rebuild scope and make include-order bugs harder to isolate.

## Test/Build Signals
The primary signal is successful compilation of PowerPlay files that include it. Any missing type or macro from shared AMDGPU, DM, KGD, CGS, or Linux headers will surface as compile errors in consumers.
