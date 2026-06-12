# Research: sources/linux/include/dt-bindings/clock/bcm-sr.h

## Purpose
This header defines Broadcom Stingray PLL clock IDs across GENPLL, LCPLL, HSLS, NITRO, USB, PCIe, and EMEM domains. It gives DTS files stable IDs for each PLL channel output. Source comments identify this as binding constants and add context such as `GENPLL 0 clock channel ID SCR HSLS FS PCIE`; `GENPLL 1 clock channel ID MHB PCIE NITRO`; `GENPLL 2 clock channel ID NITRO MHB`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 49 binding macros. Early entries include `BCM_SR_GENPLL0`, `BCM_SR_GENPLL0_125M_CLK`, `BCM_SR_GENPLL0_SCR_CLK`, `BCM_SR_GENPLL0_250M_CLK`, `BCM_SR_GENPLL0_PCIE_AXI_CLK`, `BCM_SR_GENPLL0_PAXC_AXI_X2_CLK`, and the tail includes `BCM_SR_EMEMPLL0`, `BCM_SR_EMEMPLL0_EMEM_CLK`, `BCM_SR_EMEMPLL1`, `BCM_SR_EMEMPLL1_EMEM_CLK`, `BCM_SR_EMEMPLL2`, `BCM_SR_EMEMPLL2_EMEM_CLK`. Main macro groups are `BCM_SR`: `BCM_SR_GENPLL0`, `BCM_SR_GENPLL0_125M_CLK`, `BCM_SR_GENPLL0_SCR_CLK`, `BCM_SR_GENPLL0_250M_CLK`. Numeric values span at least `BCM_SR_GENPLL0` = 0 through `BCM_SR_GENPLL0_PAXC_AXI_CLK` = 6. The Broadcom headers model provider-local arrays; count macros and unused channel placeholders keep provider table indices aligned.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_CLOCK_BCM_SR_H`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

