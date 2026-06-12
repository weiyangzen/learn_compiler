# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/cfg/bz.c

## Purpose
This file defines MAC-side base and variant configuration for BZ/GL family devices, using firmware core-release encoding rather than a simple legacy API max.

## Important APIs/Data Structures
- `IWL_BZ_UCODE_CORE_MAX` is 102 and `IWL_BZ_UCODE_API_MIN` is 100.
- `iwl_bz_base` defines 512 queues, 65536 max TFD queue size, EHT BA queue sizing, SMEM layout, checksum features, CSR MAC address offset, D3 debug area, monitor SMEM/DRAM/DBGI registers, GP2 register, PCIe L1, and core-encoded firmware API max.
- `iwl_bz_mac_cfg` is integrated, Gen2, MQ RX capable, uses UMAC peripheral offset `0x300000`, long low-latency crystal settings, and an LTR delay.
- `iwl_gl_mac_cfg` is a non-integrated BZ-family variant with similar Gen2/MQ/UMAC settings.
- `EXPORT_SYMBOL_IF_IWLWIFI_KUNIT(iwl_bz_mac_cfg)` exposes the BZ config to KUnit builds.

## Control Flow
There is no runtime code. The selected MAC config shapes Gen2 transport setup, firmware API negotiation, queue sizing for EHT, debug monitor collection, integrated timing, and PCIe power-latency behavior.

## Dependencies
- Includes `linux/module.h`, `linux/stringify.h`, `iwl-config.h`, `iwl-prph.h`, and `fw/api/txq.h`.
- Built by MVM and MLD paths according to the top-level Makefile.

## Integration Points
- RF fragments such as `rf-fm.c`, `rf-gf.c`, `rf-hr.c`, and `rf-wh.c` provide RF-side configs and firmware declarations for BZ/GL combinations.
- KUnit can reference `iwl_bz_mac_cfg` through the conditional export.
- Monitor DBGI/DRAM/SMEM register definitions integrate with debug dump logic for newer firmware.

## Risks
- API max uses `ENCODE_CORE_AS_API()`, so consumers must handle core-release encoded values correctly.
- BZ and GL share a base but differ in `integrated` and LTR settings; PCI ID mapping must choose accurately.
- EHT queue sizes and RBD counts must align with matching RF configs and firmware capabilities.

## Test/Build Signals
- Build with `CONFIG_IWLMVM` and `CONFIG_IWLMLD` should include `cfg/bz.o`.
- KUnit builds should resolve the conditional export.
- Runtime signals include correct core-release firmware matching, EHT-sized queue setup, and valid debug monitor dumps.
