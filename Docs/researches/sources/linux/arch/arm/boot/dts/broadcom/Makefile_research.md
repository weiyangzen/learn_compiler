# Research: sources/linux/arch/arm/boot/dts/broadcom/Makefile

## Purpose
Defines Broadcom ARM DTB coverage across Raspberry Pi-era BCM2835 boards, broadband/router SoCs, enterprise switch hardware, mobile parts, and set-top-box families.

## Important APIs/Data Structures
Key structures are multiple `dtb-$(CONFIG_ARCH_...)` blocks for families such as `CONFIG_ARCH_BCM2835`, `CONFIG_ARCH_BCMBCA`, `CONFIG_ARCH_BCM_5301X`, `CONFIG_ARCH_BCM_53573`, `CONFIG_ARCH_BCM_CYGNUS`, `CONFIG_ARCH_BCM_NSP`, and others. It also uses many `DTC_FLAGS_<board> := -@` assignments to enable Device Tree overlay symbol generation for Raspberry Pi-class boards.

## Control Flow
Family-specific Kconfig symbols gate distinct board groups. Overlay-enabled Raspberry Pi boards receive `-@` so overlay application remains possible after compilation. The file therefore combines two kinds of control data: architecture family target inclusion and per-board DTC flag overrides.

## Dependencies
Depends on the named `.dts` sources across the Broadcom subtree and on DTC overlay support. The overlay flags assume the corresponding downstream users expect symbol-rich DTBs rather than stripped blobs.

## Integration Points
This makefile is Broadcom’s central ARM DTB manifest, spanning several product lines that share only the vendor. It plugs all of them into the common ARM `make dtbs` path while preserving Raspberry Pi overlay requirements.

## Risks
Mixed product domains make maintenance harder: router, mobile, set-top-box, and Pi-related boards evolve differently. Forgetting `-@` on overlay-dependent boards can create runtime regressions that do not show up as compilation failures, while stale or missing DTB names reduce coverage silently.

## Test/Build Signals
Expected outputs include the full set of `bcm*` and `bcm2835-rpi*` DTBs for enabled families, with overlay-capable Pi boards compiled using `-@`. DTC failures in any one board source can interrupt the family build despite the makefile’s declarative nature.
