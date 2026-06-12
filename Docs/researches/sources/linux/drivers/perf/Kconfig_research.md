# Research: sources/linux/drivers/perf/Kconfig

## Purpose
This Kconfig file defines build-time configuration for Linux performance monitor drivers. It gates CPU PMU frameworks, uncore/interconnect PMUs, memory-controller PMUs, vendor-specific PMUs, and sourced subdirectories behind architecture, ACPI, PCI, CXL, and compile-test dependencies.

## Important APIs/Data Structures
- Top-level `menu "Performance monitor support"` depends on `PERF_EVENTS`.
- Symbols include `ARM_CCI_PMU`, `ARM_CCN`, `ARM_CMN`, `ARM_NI`, `ARM_PMU`, `ARM_PMUV3`, RISC-V PMU variants, multiple vendor uncore PMUs, `APPLE_M1_CPU_PMU`, `ALIBABA_UNCORE_DRW_PMU`, `DWC_PCIE_PMU`, `CXL_PMU`, and NVIDIA Tegra PMUs.
- The file sources additional Kconfig files for Hisilicon, Arm CoreSight system PMU, and Amlogic DDR PMU support.

## Control Flow
There is no runtime control flow. Kconfig dependency resolution determines which objects and subdirectories the perf Makefile can compile. Several options default to enabled on matching architectures, while device-specific PMUs are tristate or bool depending on expected deployment.

## Dependencies
Dependencies include architecture symbols such as `ARM`, `ARM64`, `RISCV`, `ARCH_APPLE`, `ARCH_MESON`, `ARCH_THUNDER`, `ARCH_QCOM`, `ARCH_MXC`, `ACPI`, `PCI`, `CXL_BUS`, `GENERIC_MSI_IRQ`, and `COMPILE_TEST`. Some symbols select helper frameworks such as `ARM_CCI`, `ARM_CCI400_COMMON`, `QCOM_KRYO_L2_ACCESSORS`, or `QCOM_IRQ_COMBINER`.

## Integration Points
The selected symbols drive `drivers/perf/Makefile` object inclusion. Sourced Kconfig files allow vendor subtrees to maintain their own symbol sets while staying under the perf menu.

## Risks
Incorrect dependencies can expose drivers on unsupported architectures or hide compile-test coverage. Bool symbols for CPU PMU framework pieces can be enabled implicitly, so changes must consider default architecture behavior. Submenu source ordering affects visibility and should stay synchronized with Makefile subdirectory entries.

## Test/Build Signals
Useful signals include `allyesconfig`, `allmodconfig`, and targeted architecture builds for ARM, ARM64, RISC-V, and COMPILE_TEST. Kconfig warnings about unmet selects or recursive dependencies are especially relevant for this central menu.
