# Research: sources/linux/include/dt-bindings/clock/bcm-nsp.h

## Purpose
This header defines Broadcom NSP GENPLL and LCPLL0 clock IDs for PHY, Ethernet, USB, SATA, PCIe, SDIO, and DDR reference clocks. Source comments identify this as binding constants and add context such as `GENPLL clock channel ID`; `LCPLL0 clock channel ID`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 11 binding macros. Early entries include `BCM_NSP_GENPLL`, `BCM_NSP_GENPLL_PHY_CLK`, `BCM_NSP_GENPLL_ENET_SW_CLK`, `BCM_NSP_GENPLL_USB_PHY_REF_CLK`, `BCM_NSP_GENPLL_IPROCFAST_CLK`, `BCM_NSP_GENPLL_SATA1_CLK`, and the tail includes `BCM_NSP_GENPLL_SATA1_CLK`, `BCM_NSP_GENPLL_SATA2_CLK`, `BCM_NSP_LCPLL0`, `BCM_NSP_LCPLL0_PCIE_PHY_REF_CLK`, `BCM_NSP_LCPLL0_SDIO_CLK`, `BCM_NSP_LCPLL0_DDR_PHY_CLK`. Main macro groups are `BCM_NSP`: `BCM_NSP_GENPLL`, `BCM_NSP_GENPLL_PHY_CLK`, `BCM_NSP_GENPLL_ENET_SW_CLK`, `BCM_NSP_GENPLL_USB_PHY_REF_CLK`. Numeric values span at least `BCM_NSP_GENPLL` = 0 through `BCM_NSP_GENPLL_SATA2_CLK` = 6. The Broadcom headers model provider-local arrays; count macros and unused channel placeholders keep provider table indices aligned.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_CLOCK_BCM_NSP_H`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

