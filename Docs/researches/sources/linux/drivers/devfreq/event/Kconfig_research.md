# Research: sources/linux/drivers/devfreq/event/Kconfig

## Purpose
This Kconfig file defines the configuration surface for devfreq event providers. It gates the event-device framework subtree and exposes per-SoC event drivers used to feed utilization or bandwidth measurements into devfreq users.

## Important APIs/data structures
- `menuconfig PM_DEVFREQ_EVENT`: top-level boolean switch for devfreq event support.
- Driver options:
  - `CONFIG_DEVFREQ_EVENT_EXYNOS_NOCP`
  - `CONFIG_DEVFREQ_EVENT_EXYNOS_PPMU`
  - `CONFIG_DEVFREQ_EVENT_ROCKCHIP_DFI`
- Dependency and select relationships:
  - Exynos NoCP selects `PM_OPP` and `REGMAP_MMIO`
  - Exynos PPMU selects `PM_OPP`
  - architecture or `COMPILE_TEST` constraints limit normal visibility

## Control flow
- If `PM_DEVFREQ_EVENT` is disabled, the entire event driver menu is absent and none of the event providers in the sibling Makefile are built.
- If enabled, individual tristate options decide whether the NoCP, PPMU, and Rockchip DFI drivers are built-in, modular, or omitted.
- The `select` lines ensure lower-level infrastructure required by those drivers is pulled in automatically.

## Dependencies
- Kconfig depends on the generic kernel configuration system.
- Individual options depend on SoC families (`ARCH_EXYNOS`, `ARCH_ROCKCHIP`) or `COMPILE_TEST`.
- Build-time coupling exists with `drivers/devfreq/event/Makefile`.

## Integration points
- Controls whether the provider drivers can register `struct devfreq_event_dev` instances.
- Enables devfreq clients such as Exynos bus or Rockchip DMC drivers to resolve event sources via DT only when matching providers are configured.

## Risks
- Misconfiguration can produce probe deferrals or nonfunctional devfreq consumers if a consumer is enabled but its event provider is not.
- `select PM_OPP`/`REGMAP_MMIO` hides some dependency complexity, so build success does not guarantee DT compatibility at runtime.

## Test/build signals
- The strongest build signal is whether the expected objects appear in the built image/module set according to the chosen tristate values.
- `COMPILE_TEST` support indicates these drivers are expected to at least compile outside their native SoCs.
