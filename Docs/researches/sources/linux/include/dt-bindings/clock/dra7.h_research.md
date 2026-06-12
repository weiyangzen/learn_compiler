# Research: sources/linux/include/dt-bindings/clock/dra7.h

## Purpose
This header defines TI DRA7 clock-control register indices across MPU, DSP, IPU, RTC, core, L3/L4, DMA, EMIF, ATL, L4 peripheral, DSS, GPU, IVA, camera, and wakeup domains. Source comments identify this as binding constants and add context such as `mpu clocks`; `dsp1 clocks`; `ipu1 clocks`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 152 binding macros. Early entries include `DRA7_CLKCTRL_OFFSET`, `DRA7_CLKCTRL_INDEX(offset)`, `DRA7_MPU_MPU_CLKCTRL`, `DRA7_DSP1_MMU0_DSP1_CLKCTRL`, `DRA7_IPU1_MMU_IPU1_CLKCTRL`, `DRA7_IPU_CLKCTRL_OFFSET`, and the tail includes `DRA7_WKUPAON_TIMER1_CLKCTRL`, `DRA7_WKUPAON_TIMER12_CLKCTRL`, `DRA7_WKUPAON_COUNTER_32K_CLKCTRL`, `DRA7_WKUPAON_UART10_CLKCTRL`, `DRA7_WKUPAON_DCAN1_CLKCTRL`, `DRA7_WKUPAON_ADC_CLKCTRL`. Main macro groups are `DRA7_L4PER`: `DRA7_L4PER_CLKCTRL_OFFSET`, `DRA7_L4PER_CLKCTRL_INDEX(offset)`, `DRA7_L4PER_TIMER10_CLKCTRL`, `DRA7_L4PER_TIMER11_CLKCTRL`; `DRA7_L4PER2`: `DRA7_L4PER2_CLKCTRL_OFFSET`, `DRA7_L4PER2_CLKCTRL_INDEX(offset)`, `DRA7_L4PER2_L4_PER2_CLKCTRL`, `DRA7_L4PER2_PRUSS1_CLKCTRL`; `DRA7_L4CFG`: `DRA7_L4CFG_L4_CFG_CLKCTRL`, `DRA7_L4CFG_SPINLOCK_CLKCTRL`, `DRA7_L4CFG_MAILBOX1_CLKCTRL`, `DRA7_L4CFG_MAILBOX2_CLKCTRL`; `DRA7_IPU`: `DRA7_IPU_CLKCTRL_OFFSET`, `DRA7_IPU_CLKCTRL_INDEX(offset)`, `DRA7_IPU_MCASP1_CLKCTRL`, `DRA7_IPU_TIMER5_CLKCTRL`; `DRA7_L3INIT`: `DRA7_L3INIT_MMC1_CLKCTRL`, `DRA7_L3INIT_MMC2_CLKCTRL`, `DRA7_L3INIT_USB_OTG_SS2_CLKCTRL`, `DRA7_L3INIT_USB_OTG_SS3_CLKCTRL`. Function-like macros (`DRA7_CLKCTRL_INDEX(offset)`, `DRA7_IPU_CLKCTRL_INDEX(offset)`, `DRA7_VPE_CLKCTRL_INDEX(offset)`, `DRA7_ATL_CLKCTRL_INDEX(offset)`, `DRA7_PCIE_CLKCTRL_INDEX(offset)`, `DRA7_GMAC_CLKCTRL_INDEX(offset)`, `DRA7_L4PER_CLKCTRL_INDEX(offset)`, `DRA7_L4SEC_CLKCTRL_INDEX(offset)`, `DRA7_L4PER2_CLKCTRL_INDEX(offset)`, `DRA7_L4PER3_CLKCTRL_INDEX(offset)`) are important because consumers rely on their arithmetic, not just symbolic names. Numeric values span at least `DRA7_ATL_CLKCTRL_OFFSET` = 0 through `DRA7_L4SEC_CLKCTRL_OFFSET` = 416. The `PMC_*` type constants and `AT91_PMC_*` bit masks are status/specifier helpers rather than separate C functions.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `__DT_BINDINGS_CLK_DRA7_H`. The license marker is `SPDX-License-Identifier: GPL-2.0-only`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays. Count or maximum macros are integration aids for provider array sizing and validation. The offset/index macros also bind this header to TI PRCM register layout, so register block offsets and Device Tree IDs move together.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling. Changing helper macro arithmetic can silently remap many IDs even when individual macro names do not change.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve. Provider tests should compare descriptor-array length against the count or max macro. Offset-helper users should be checked with representative register offsets to verify the generated IDs match provider tables.

