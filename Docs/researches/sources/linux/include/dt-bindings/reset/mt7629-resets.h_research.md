# Research: sources/linux/include/dt-bindings/reset/mt7629-resets.h

## Purpose
This header defines devicetree-visible reset IDs for the MediaTek MT7629 SoC reset controller blocks. It is a binding contract rather than runtime code: device tree sources include these macros so `resets = <...>` cells stay symbolic while the matching reset-controller driver interprets the numeric IDs. The header contains 71 lines and uses the include guard `_DT_BINDINGS_RESET_CONTROLLER_MT7629`. The first exported symbol is `MT7629_INFRA_EMI_MPU_RST` and the last is `MT7629_ETHSYS_PPE_RST`.

## Important APIs/Data Structures
The public API is the set of C preprocessor constants exported to devicetree sources and reset-controller users. 52 exported defines were parsed; 52 have literal numeric values spanning 0..47 with 36 unique value(s) and 5 gap(s). The exported symbols are concentrated in these namespace/family groups: `MT7629_INFRA` (20), `MT7629_PERI` (11), `MT7629_ETHSYS` (9), `MT7629_PCIE1` (5), `MT7629_PCIE0` (5), `MT7629_SSUSB` (2).

Key families in this file:
- `MT7629_INFRA`: 20 defines, values 0..47; examples `MT7629_INFRA_EMI_MPU_RST`, `MT7629_INFRA_UART5_RST`, `MT7629_INFRA_CIRQ_EINT_RST`.
- `MT7629_PERI`: 11 defines, values 0..36; examples `MT7629_PERI_UART0_SW_RST`, `MT7629_PERI_UART1_SW_RST`, `MT7629_PERI_UART2_SW_RST`.
- `MT7629_ETHSYS`: 9 defines, values 0..31; examples `MT7629_ETHSYS_SYS_RST`, `MT7629_ETHSYS_MCM_RST`, `MT7629_ETHSYS_HSDMA_RST`.
- `MT7629_PCIE0`: 5 defines, values 27..31; examples `MT7629_PCIE0_CORE_RST`, `MT7629_PCIE0_MMIO_RST`, `MT7629_PCIE0_HRST`.
- `MT7629_PCIE1`: 5 defines, values 19..23; examples `MT7629_PCIE1_CORE_RST`, `MT7629_PCIE1_MMIO_RST`, `MT7629_PCIE1_HRST`.
- `MT7629_SSUSB`: 2 defines, values 3..4; examples `MT7629_SSUSB_PHY_PWR_RST`, `MT7629_SSUSB_MAC_PWR_RST`.

Duplicate numeric groups include `MT7629_INFRA_EMI_MPU_RST`, `MT7629_PERI_UART0_SW_RST`, `MT7629_ETHSYS_SYS_RST`; `MT7629_INFRA_UART5_RST`, `MT7629_PERI_UART2_SW_RST`, `MT7629_ETHSYS_MCM_RST`; `MT7629_INFRA_CIRQ_EINT_RST`, `MT7629_SSUSB_PHY_PWR_RST`; `MT7629_INFRA_APXGPT_RST`, `MT7629_SSUSB_MAC_PWR_RST`; `MT7629_INFRA_SCPSYS_RST`, `MT7629_ETHSYS_HSDMA_RST`. Additional duplicate-value groups: 8. These constants are the data structure: each macro name provides a stable semantic handle for one reset line, reset bit, restart signal, or controller-specific reset selector.

## Control Flow
There is no executable control flow in this header. The effective flow is compile-time substitution: a DTS or driver includes the header, uses a symbolic reset macro, the preprocessor replaces it with the numeric value, and the reset-controller framework later passes that ID to the matching provider. Ordering in the file follows hardware/provider groupings rather than function calls.

## Dependencies
It has no local `#include` dependencies. Aside from the C preprocessor and include guard, the header depends on the corresponding SoC reset-controller binding semantics remaining aligned with these numeric assignments. No functions, structs, or runtime Linux APIs are declared here.

## Integration Points
The main integration point is devicetree source using this header under `include/dt-bindings/reset/`. The numeric IDs must match the reset table/register layout implemented by the associated reset, clock, CRU, CCU, GCC, MMCC, GPUCC, NSSCC, RCC, firmware, or subsystem provider. Downstream board DTS files, binding YAML examples, and reset-controller drivers consume these names indirectly through `resets` and reset-name properties.

## Risks
13 numeric value(s) are shared by multiple symbols, so reviewers should confirm aliases are intentional rather than collisions. The numeric space has 5 gap(s), which is normal for hardware bit/register layouts but risky if renumbered casually. Adding or removing defines should preserve existing numeric assignments and be reviewed with the matching binding YAML, dts users, and controller driver tables.

## Test/Build Signals
Build coverage is primarily preprocessor and devicetree-schema coverage: headers must compile in DTS/C contexts, and any consumer using a renamed or missing macro will fail during dtbs builds. Because some numeric IDs are intentionally reused or aliased, simple uniqueness checks need family/register context. A useful review signal for this file is whether every new macro has a matching hardware/provider entry and whether existing numeric values remain unchanged for ABI compatibility.
