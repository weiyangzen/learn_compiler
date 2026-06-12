# Research: sources/linux/arch/arm/boot/dts/aspeed/Makefile

## Purpose
Defines the large DTB inventory for Aspeed BMC and evaluation-board platforms across AST2500 and AST2600 families and many vendor products.

## Important APIs/Data Structures
The file is a single large `dtb-$(CONFIG_ARCH_ASPEED)` manifest listing generic EVBs plus many vendor-specific BMC board descriptions (`amd`, `ampere`, `facebook`, `ibm`, `nvidia`, `opp`, and others).

## Control Flow
If `CONFIG_ARCH_ASPEED` is enabled, all listed BMC/evaluation DTBs become build targets. The makefile itself contains no branching beyond that single architecture gate.

## Dependencies
Depends on a broad set of Aspeed board DTS files in the subtree and on the common ARM DTC rules. The single-symbol gating assumes all these boards remain under the same architecture umbrella.

## Integration Points
This manifest is effectively the catalog of supported Aspeed BMC products for ARM DT builds. It lets one architecture configuration build a wide hardware matrix used by server-management firmware and board bring-up flows.

## Risks
Long flat target lists are easy to let drift: products can be added, renamed, or removed without any structural cues. Because server BMC platforms are numerous, missing entries directly reduce continuous build coverage for vendor DTS changes.

## Test/Build Signals
With `CONFIG_ARCH_ASPEED=y`, `make dtbs` should emit the full set of `aspeed-*` and `aspeed-bmc-*` artifacts. Build failures typically point to source-level DTS breakage in one board file because this manifest itself is structurally simple.
