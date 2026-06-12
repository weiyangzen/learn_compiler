# Research: sources/linux/drivers/dma/qcom/Kconfig

## Purpose
This `Kconfig` file declares the Qualcomm DMA-driver build options under `drivers/dma/qcom/`, including ADM, BAM DMA, GPI DMA, and HIDMA variants. Within the listed work item, it is the configuration entry point for `bam_dma.c`.

## Important APIs and Data Structures
- `config QCOM_BAM_DMA`: tristate switch for the BAM DMA driver.
- `depends on ARCH_QCOM || (COMPILE_TEST && OF && ARM)`: constrains BAM DMA to Qualcomm targets or limited compile-test environments with DT support.
- `select DMA_ENGINE` and `select DMA_VIRTUAL_CHANNELS`: enforce the subsystem dependencies required by `bam_dma.c`.
- Neighboring symbols (`QCOM_ADM`, `QCOM_GPI_DMA`, `QCOM_HIDMA_MGMT`, `QCOM_HIDMA`) show the broader directory structure and build partitioning for Qualcomm DMA controllers.

## Control Flow
- Kconfig does not execute runtime logic, but it controls whether `CONFIG_QCOM_BAM_DMA` exists and whether the BAM driver is compiled.
- The dependency expression means BAM DMA is not generally available for arbitrary architectures during compile testing; OF and ARM are explicitly required outside native Qualcomm builds.
- `select DMA_VIRTUAL_CHANNELS` is important because the implementation uses `virt-dma`.

## Dependencies
- Kconfig-level dependencies on `ARCH_QCOM`, `COMPILE_TEST`, `OF`, and `ARM`.
- Subsystem dependencies on `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS`.
- Indirect coupling to `qcom/Makefile`, where `CONFIG_QCOM_BAM_DMA` maps to `bam_dma.o`.

## Integration Points
- Integrates the BAM driver into the kernel configuration menu and ensures the right dmaengine helpers are enabled automatically.
- The help text documents BAM DMA as a controller for a variety of on-chip Qualcomm devices, which matches the DT/controller-registration model in `bam_dma.c`.

## Risks
- The dependency expression is narrow; build coverage outside Qualcomm platforms is limited compared with simpler `COMPILE_TEST` enablement.
- Because `select DMA_VIRTUAL_CHANNELS` is forced, changes in virt-dma interfaces can become hidden transitive dependencies rather than explicit review points.
- Kconfig help is brief and does not document runtime requirements like DT properties (`qcom,ee`, optional remote-control flags), so integrators must look into the driver.

## Test and Build Signals
- Primary build signal is `CONFIG_QCOM_BAM_DMA`; when enabled, the Makefile will compile `bam_dma.o`.
- `COMPILE_TEST` support provides a limited non-native build signal for the driver, but only when OF and ARM are also enabled.
- No runtime tests are defined here; this file only gates compilation and dependency selection.
