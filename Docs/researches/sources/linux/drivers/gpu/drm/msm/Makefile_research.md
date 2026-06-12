# Research: sources/linux/drivers/gpu/drm/msm/Makefile

## Purpose
The MSM Makefile assembles the Qualcomm MSM DRM driver, Adreno GPU support, optional display backends, connector blocks, DSI PHY variants, generated register headers, and include paths. It also defines the register XML-to-C header generation rules used by Adreno and display code.

## Important APIs/Data Structures
- `ccflags-y` adds source, generated-header, DPU, DSI, and DP include paths.
- `adreno-y` lists core Adreno objects and catalog files, including `adreno/a2xx_catalog.o`.
- `msm-y` lists core DRM/GEM/GPU/scheduler/submitqueue objects.
- `msm-display-*` lists HDMI, MDP4, MDP5, DPU, MDSS, KMS, DP, DSI, and DSI PHY objects keyed by Kconfig.
- `ADRENO_HEADERS` and `DISPLAY_HEADERS` enumerate generated register headers.
- Pattern rules generate `$(obj)/generated/%.xml.h` from XML register descriptions via `registers/gen_header.py`.

## Control Flow
When `CONFIG_DRM_MSM` is enabled, kbuild links `msm.o` from `msm-y`. The Makefile always includes Adreno objects in `msm-y`, conditionally adds display objects when KMS and subfeatures are enabled, and makes object files depend on generated register headers. Header generation uses `--validate` only when `CONFIG_DRM_MSM_VALIDATE_XML=y`.

## Dependencies
The file depends on Kconfig symbols from `msm/Kconfig`, Python 3, the XML register descriptions, `rules-fd.xsd`, and the generated include directory. Display object inclusion depends on DRM MSM KMS, DP, DSI, HDMI, MDP, and DPU options.

## Integration Points
`a2xx_catalog.c` is built through `adreno-y`. Display backend source files are included through `msm-display-y` and then folded into `msm-y` when `CONFIG_DRM_MSM_KMS` is enabled. Generated headers are prerequisites for corresponding Adreno and display objects.

## Risks
- Missing or stale generated headers break large portions of the driver.
- Conditional object lists must stay synchronized with Kconfig symbols and source file names.
- The DP line uses `msm-display-$(CONFIG_DRM_MSM_DP)+=` without a space before `+=`, which kbuild accepts as an append to the expanded variable but is easy to misread.
- XML validation behavior changes with host Python/lxml availability.

## Test/Build Signals
Build signals include successful generation of all `ADRENO_HEADERS` and `DISPLAY_HEADERS`, compilation of `adreno/a2xx_catalog.o`, and correct object inclusion for selected DP/DSI/HDMI/MDP/DPU configurations.
