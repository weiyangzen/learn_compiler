# Research: sources/linux/drivers/virt/coco/Kconfig

## Purpose
Defines the top-level confidential-computing driver menu glue under `drivers/virt/coco`. It conditionally includes CoCo guest feature Kconfig files only when `VIRT_DRIVERS` is enabled and declares the internal `TSM` core symbol.

## Important APIs/Data Structures
The important symbols are sourced submenus for `EFI_SECRET`, `ARM_PKVM_GUEST`, `SEV_GUEST`, `TDX_GUEST_DRIVER`, `ARM_CCA_GUEST`, and shared guest TSM support. `config TSM` is a hidden bool used to build the TSM class device core.

## Control Flow
Kconfig evaluation enters the `if VIRT_DRIVERS` block, sources each subordinate Kconfig, then defines `TSM` after the block. Subordinate options select TSM-related symbols as needed.

## Dependencies
Depends on the broader kernel Kconfig environment and `VIRT_DRIVERS`. The sourced files define their own architecture and feature dependencies.

## Integration Points
This file is the aggregation point that makes CoCo subdrivers visible to kernel configuration. Its `TSM` symbol aligns with `drivers/virt/coco/Makefile`, which builds `tsm-core.o` when selected.

## Risks
Because most functionality is only reachable inside `if VIRT_DRIVERS`, missing that parent option hides all sourced CoCo drivers. The hidden `TSM` symbol has no prompt, so only selecting drivers or other symbols can enable it.

## Test/Build Signals
Configuration tests should verify that the sourced options appear only with `VIRT_DRIVERS`, and that selecting TSM users causes `CONFIG_TSM` or shared TSM guest symbols to drive the expected objects.
