# Research: sources/linux/include/dt-bindings/clock/berlin2q.h

## Purpose
This header defines Marvell Berlin2Q clock tree IDs for the BG2Q variant. It covers system, graphics, peripheral, audio/video, USB3, PCIe, SDIO, NFC, memory, timer, and CPU clocks. Source comments identify this as binding constants and add context such as `Berlin2 BG2Q clock tree IDs`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 28 binding macros. Early entries include `CLKID_SYS`, `CLKID_DRMFIGO`, `CLKID_CFG`, `CLKID_GFX2D`, `CLKID_ZSP`, `CLKID_PERIF`, and the tail includes `CLKID_SDIO`, `CLKID_NFC`, `CLKID_SMEMC`, `CLKID_PCIE`, `CLKID_TWD`, `CLKID_CPU`. Main macro groups are `CLKID_NFC`: `CLKID_NFC_ECC`, `CLKID_NFC`; `CLKID_SYS`: `CLKID_SYS`; `CLKID_DRMFIGO`: `CLKID_DRMFIGO`; `CLKID_CFG`: `CLKID_CFG`; `CLKID_GFX2D`: `CLKID_GFX2D`. Numeric values span at least `CLKID_SYS` = 0 through `CLKID_CPU` = 27. The `CLKID_*` namespace is a flat clock-provider output index list; consumers pass these values in `clocks` specifiers.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. This file has no conventional include guard, so repeated inclusion relies on the constants being identical definitions. The license marker is `SPDX-License-Identifier: GPL-2.0`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling. The absence of an include guard increases the cost of accidental duplicate or conflicting definitions if this file is included through multiple paths.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

