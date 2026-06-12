# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn30.h

## Purpose
`dmub_dcn30.h` declares the DCN30 DMUB register table and the DCN30-specific hardware function overrides for firmware backdoor loading and region window setup.

## Important APIs/Data Structures
The header exposes `dmub_srv_dcn30_regs` as a `struct dmub_srv_common_regs`. It declares `dmub_dcn30_backdoor_load` and `dmub_dcn30_setup_windows`, both operating on `struct dmub_srv`, `struct dmub_window`, and related region structures inherited through `dmub_dcn20.h`.

## Control Flow
There is no runtime control flow in the header. It defines the public interface that allows dispatch code to substitute DCN30 load/window behavior while keeping the broader DCN20 function set available.

## Dependencies
The header includes `dmub_dcn20.h`, reusing the common register table type and baseline hardware function declarations.

## Integration Points
It is included by `dmub_dcn30.c` and by any ASIC dispatch code that binds DCN30 hardware functions. The Makefile must include `dmub_dcn30.o` for the declared table and functions to link.

## Risks
Only two overrides are declared here; using inherited DCN20 functions assumes all other behavior is compatible. Any future DCN30 divergence needs explicit declarations and implementation updates.

## Test/Build Signals
Compilation validates that common DCN20 types are visible. Link success validates that `dmub_dcn30.c` supplies the register table and both overrides.
