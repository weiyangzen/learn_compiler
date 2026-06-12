# Research: sources/linux/drivers/hte/Makefile

## Purpose
This Makefile maps HTE Kconfig symbols to the generic HTE framework, NVIDIA Tegra provider, and NVIDIA Tegra test driver objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_HTE) += hte.o` builds the generic framework.
- `obj-$(CONFIG_HTE_TEGRA194) += hte-tegra194.o` builds the Tegra provider.
- `obj-$(CONFIG_HTE_TEGRA194_TEST) += hte-tegra194-test.o` builds the sample test consumer.

## Control Flow
- Kbuild evaluates each tristate/bool option independently.
- The framework must be enabled for normal provider/consumer usage.
- Provider and test objects are linked built-in or as modules according to their Kconfig values.

## Dependencies
- Uses Kconfig dependency checks from `drivers/hte/Kconfig`; the Makefile itself only maps symbols to object files.
- The test object depends at source level on exported APIs from `hte.o`, and the Tegra provider depends on HTE registration APIs plus GPIO timestamp hooks.

## Integration Points
- Connects the HTE core and optional drivers into the kernel build.
- Keeps provider and sample consumer separate, allowing systems to build the framework without NVIDIA-specific code.

## Risks
- Building the test driver without a matching device-tree node does not exercise anything at runtime.
- If `HTE_TEGRA194_TEST` is enabled only through `COMPILE_TEST`, runtime assumptions in the test source may not hold.

## Test/Build Signals
- Successful HTE builds produce `hte.o`; Tegra-enabled builds produce `hte-tegra194.o`; test-enabled builds produce `hte-tegra194-test.o`.
- Link errors around `devm_hte_register_chip()` or `devm_hte_request_ts_ns()` indicate the framework object is missing or misconfigured.
