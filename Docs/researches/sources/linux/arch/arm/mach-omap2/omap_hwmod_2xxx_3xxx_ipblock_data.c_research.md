# Research: sources/linux/arch/arm/mach-omap2/omap_hwmod_2xxx_3xxx_ipblock_data.c

## Purpose
`omap_hwmod_2xxx_3xxx_ipblock_data.c` holds small shared class metadata reused by both OMAP2xxx and OMAP3xxx hwmod tables. Instead of declaring full modules, it centralizes common class descriptors for UART, VENC, L3/L4 interconnect nodes, MPU, IVA, and HDQ1W.

## Important APIs/data structures
- `omap2_uart_sysc` and exported `omap2_uart_class` define the shared UART sysconfig layout and idle/reset capabilities.
- `omap2_venc_hwmod_class` supplies the shared display encoder class tag.
- `l3_hwmod_class`, `l4_hwmod_class`, `mpu_hwmod_class`, and `iva_hwmod_class` provide reusable class records for core fabric and processor-like blocks.
- `omap2_hdq1w_sysc` and exported `omap2_hdq1w_class` define the shared HDQ/1-wire sysconfig data and reset callback (`omap_hdq1w_reset`).

## Control flow
- This file is purely declarative. It contributes exported class objects that other SoC data files reference when instantiating concrete `struct omap_hwmod` records.
- The control flow impact happens later, when `omap_hwmod.c` consumes these class pointers during `_setup_reset()`, `_enable_sysc()`, and other lifecycle operations.

## Dependencies
- Uses `omap_hwmod.h` for class/sysconfig definitions.
- Includes `hdq1w.h` for the HDQ reset callback and `omap_hwmod_common_data.h` for shared sysconfig bit-layout descriptors.
- Pulls Linux DMA headers, though the visible file content in this subset is centered on class declarations rather than DMA tables.

## Integration points
- OMAP2xxx and OMAP3xxx data files import these shared classes to avoid repeating identical sysconfig descriptions.
- Because the classes are exported, they shape runtime behavior across multiple SoC files: a change here would affect UART or HDQ reset and idle semantics in every consuming platform file.
- `l3_hwmod_class` and `l4_hwmod_class` also provide the class identity used by `omap_hwmod_for_each_by_class()` or debug filtering in the core.

## Risks
- The shared nature of these classes means a small sysconfig change has broad blast radius across OMAP2 and OMAP3 families.
- The file is intentionally sparse, so hidden assumptions live in consumers; for example, class names like `"l3"` and `"uart"` become API-like keys elsewhere.
- There is no local validation that consuming modules actually match the shared register layout.

## Test/build signals
- Build signal: exported class symbols such as `omap2_uart_class` and `omap2_hdq1w_class` must satisfy references from multiple SoC data files.
- Runtime signal: successful reset/idle behavior of UART and HDQ modules on both OMAP2xxx and OMAP3xxx indirectly validates these shared class definitions.
- No tests are embedded in this file; regressions would surface as cross-platform behavior changes rather than isolated failures.
