# Research: sources/linux/include/dt-bindings/clock/google,gs101-acpm.h

## Purpose
This header defines Google GS101 ACPM DVFS clock IDs. The IDs map DTS clock specifiers to ACPM-controlled voltage/frequency domains such as MIF, INT, CPU clusters, G3D, TPU, camera, MFC, display, and BO. Source comments identify this as binding constants and add context such as `Device Tree binding constants for Google gs101 ACPM clock controller.`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 14 binding macros. Early entries include `GS101_CLK_ACPM_DVFS_MIF`, `GS101_CLK_ACPM_DVFS_INT`, `GS101_CLK_ACPM_DVFS_CPUCL0`, `GS101_CLK_ACPM_DVFS_CPUCL1`, `GS101_CLK_ACPM_DVFS_CPUCL2`, `GS101_CLK_ACPM_DVFS_G3D`, and the tail includes `GS101_CLK_ACPM_DVFS_INTCAM`, `GS101_CLK_ACPM_DVFS_TNR`, `GS101_CLK_ACPM_DVFS_CAM`, `GS101_CLK_ACPM_DVFS_MFC`, `GS101_CLK_ACPM_DVFS_DISP`, `GS101_CLK_ACPM_DVFS_BO`. Main macro groups are `GS101_CLK`: `GS101_CLK_ACPM_DVFS_MIF`, `GS101_CLK_ACPM_DVFS_INT`, `GS101_CLK_ACPM_DVFS_CPUCL0`, `GS101_CLK_ACPM_DVFS_CPUCL1`. Numeric values span at least `GS101_CLK_ACPM_DVFS_MIF` = 0 through `GS101_CLK_ACPM_DVFS_BO` = 13.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_DT_BINDINGS_CLOCK_GOOGLE_GS101_ACPM_H`. The license marker is `SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause)`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

