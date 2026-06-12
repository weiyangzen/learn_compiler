# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/aldebaran_ppt.h

## Purpose
This header declares the Aldebaran SMU13 power-play-table integration surface and the local DPM table shapes used by Aldebaran-specific PPT code. It is a data-contract file: it does not implement behavior, but it fixes the maximum DPM/PCIe table dimensions and exposes the function that installs Aldebaran PPT callbacks into a `struct smu_context`.

## Important APIs/Data Structures
- `aldebaran_set_ppt_funcs(struct smu_context *smu)` is the external hook used by SMU device-selection code to bind Aldebaran-specific `pptable_funcs`.
- `ALDEBARAN_UMD_PSTATE_*` constants identify preferred UMD pstate levels for gfx, SOC, and memory clocks.
- `MAX_DPM_NUMBER` caps per-clock DPM levels at 16.
- `ALDEBARAN_MAX_PCIE_CONF` caps PCIe configurations at 2.
- `struct aldebaran_dpm_level` stores an enabled flag, a clock/value, and one auxiliary parameter.
- `struct aldebaran_dpm_state` stores soft/hard min and max level indices.
- `struct aldebaran_single_dpm_table` combines a level count, min/max state, and fixed-size `aldebaran_dpm_level` array.
- `struct aldebaran_pcie_table` stores PCIe generation, lane count, and LCLK entries.
- `struct aldebaran_dpm_table` aggregates SOC, GFX, memory, media, fabric, and PCIe DPM tables.

## Control Flow
There is no executable control flow in this header. Runtime control begins when other SMU initialization code calls `aldebaran_set_ppt_funcs()`, after which Aldebaran implementation code is expected to allocate/populate the declared DPM structures and register its PPT operations.

## Dependencies
The header depends on the surrounding AMDGPU SMU type environment for `struct smu_context`, `bool`, and fixed-width integer types. It intentionally avoids including other headers itself, so users must include it from compilation units that already have the required kernel and SMU type definitions.

## Integration Points
- PPT registration: `aldebaran_set_ppt_funcs()` is the exported integration point.
- DPM/sysfs reporting: the table structures provide the backing shape for clock and PCIe level reporting or limiting in Aldebaran PPT code.
- Power management policy: UMD pstate constants are consumed by performance-level policy code when choosing standard/peak/min clock levels.

## Risks
- Fixed-size arrays require implementation code to validate counts before writing levels.
- The header relies on include-order context for type definitions; standalone inclusion without the right prerequisites can fail.
- Any firmware/table format change that increases the number of DPM or PCIe levels beyond these constants needs a coordinated structure update.

## Test/Build Signals
- Build signal: successful compilation of Aldebaran PPT implementation and any file including this header validates type visibility and declaration consistency.
- Runtime signal: correct `pp_dpm_*` and PCIe level output on Aldebaran hardware indicates the DPM table shape is populated consistently.
- Negative signal: out-of-bounds level counts, malformed sysfs clock output, or build errors around `struct smu_context`/integer types point to integration or table-shape drift.
