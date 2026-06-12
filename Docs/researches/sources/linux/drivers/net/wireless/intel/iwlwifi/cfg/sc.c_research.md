# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/cfg/sc.c

## Purpose
This file defines MAC-side configuration and firmware declarations for the SC family and SC2 stepping combinations.

## Important APIs/Data Structures
- `IWL_SC_UCODE_CORE_MAX` is 102 and `IWL_SC_UCODE_API_MIN` is 100.
- Firmware prefixes include SC A FM B/C, SC A WH A, SC2 A FM C, and SC2 A WH A.
- `iwl_sc_base` defines 512 queues, 65536 max TFD queue size, EHT BA queue size, SMEM layout, checksum features, CSR MAC address offset, D3 debug range, monitor SMEM/DRAM/DBGI registers, GP2 register, PCIe L1, and core-encoded API max.
- `iwl_sc_mac_cfg` marks the family as `IWL_DEVICE_FAMILY_SC`, integrated, Gen2, MQ RX capable, with UMAC peripheral offset, long low-latency crystal settings, and 2500 us LTR delay.
- `IWL_CORE_FW()` declares all SC/SC2 firmware prefixes using the SC core maximum.

## Control Flow
The file is static configuration only. Runtime code consumes `iwl_sc_mac_cfg` after matching to configure transport queues, firmware compatibility, debug monitor registers, integrated timing, and power latency.

## Dependencies
- Includes `linux/module.h`, `linux/stringify.h`, `iwl-config.h`, `iwl-prph.h`, and `fw/api/txq.h`.
- Built by MVM and MLD paths through `cfg/sc.o`.

## Integration Points
- RF fragments such as `rf-fm.c`, `rf-gf.c`, `rf-hr.c`, and `rf-wh.c` combine with this MAC config for full device entries.
- Core firmware declarations expose SC/SC2 stepping firmware to module metadata.
- Debug monitor register fields integrate with firmware dump/trace support.

## Risks
- SC and SC2 prefixes differ by RF pairing and stepping; PCI mapping must choose matching firmware.
- Core-release API encoding must be handled consistently with RF fragments using API 100 or core max values.
- EHT queue size and debug offsets are generation-specific.

## Test/Build Signals
- Build with `CONFIG_IWLMVM` and `CONFIG_IWLMLD` should compile `cfg/sc.o`.
- Runtime signals include correct SC/SC2 firmware request, successful Gen2/EHT queue setup, MQ RX operation, and valid debug monitor dumps.
