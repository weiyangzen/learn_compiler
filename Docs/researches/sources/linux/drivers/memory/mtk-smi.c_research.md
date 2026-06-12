# Research: sources/linux/drivers/memory/mtk-smi.c

## Purpose
This MediaTek SMI driver manages common SMI blocks and local arbiters (larbs) used by multimedia clients and the IOMMU. It enables clocks, configures per-SoC bus selection and outstanding transaction limits, programs larb MMU/bank controls, and integrates larbs with the component framework.

## Important APIs/Data Structures
`struct mtk_smi` is shared common/larb clock and MMIO state. `struct mtk_smi_larb` adds larb base, common-device link, generation data, larb id, MMU bitmap, and bank array. `struct mtk_smi_common_plat` describes common block type, GALS clocks, bus selection, and init register pairs. `struct mtk_smi_larb_gen` supplies per-SoC port configuration, direct-to-common masks, flags, and OSTD tables.

## Control Flow
The module registers two platform drivers. Common probe resolves platform data, gets required clocks, maps common or AO registers, links sub-common blocks to their parent common, enables runtime PM, and stores driver data. Larb probe maps registers, gets clocks, links to common, enables runtime PM, and registers component ops. Component bind finds the larb's IOMMU data entry and stores MMU/bank pointers. Runtime resume enables clocks and programs common init/bus-select registers or larb port settings; suspend disables clocks and may enable sleep protection.

## Dependencies
The driver depends on OF match data, clk bulk APIs, runtime PM, device links, component framework, MediaTek IOMMU larb data from `<soc/mediatek/smi.h>`, DT memory port bindings, and ARM SMCCC secure calls for SoCs whose MMU enable bits live in secure world.

## Integration Points
Compatibles cover many MT27xx/MT67xx/MT68xx/MT81xx/MT83xx SMI common and larb blocks. The `mediatek,smi` phandle links larbs or sub-common blocks to their supplier. IOMMU master setup provides the `struct mtk_smi_larb_iommu` array consumed during component bind.

## Risks
Per-SoC tables are dense and easy to misalign with larb IDs or port counts. Secure-world configuration can fail and abort resume. Device-link lifetime requires paired `put_device()` and `device_link_remove()`. Sleep-control polling has a TODO for reset on failure.

## Test/Build Signals
Build signals include both platform drivers, OF tables, SMCCC availability, and MediaTek binding headers. Runtime signals include deferred probe until common devices are ready, runtime PM clock transitions, successful component bind, correct `SMI_BUS_SEL` programming, and IOMMU-enabled multimedia clients.
