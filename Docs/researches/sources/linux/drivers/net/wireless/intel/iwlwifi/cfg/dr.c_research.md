# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/cfg/dr.c

## Purpose
This file defines MAC/base configuration and firmware declaration for the DR family, a newer integrated Gen2/EHT iwlwifi device family.

## Important APIs/Data Structures
- `IWL_DR_UCODE_CORE_MAX` is 102 and `IWL_DR_UCODE_API_MIN` is 100.
- `IWL_DR_A_PE_A_FW_PRE` names the DR/PE firmware prefix.
- `iwl_dr_base` defines 512 queues, 65536 max TFD queue size, EHT BA queue sizing, SMEM layout, checksum features, CSR MAC address offset, D3 debug range, monitor SMEM/DRAM/DBGI registers, GP2 register, PCIe L1, and core-encoded firmware API max.
- `iwl_dr_mac_cfg` marks the family as `IWL_DEVICE_FAMILY_DR`, integrated, Gen2, MQ RX capable, with UMAC peripheral offset, long low-latency crystal timing, and 2500 us LTR delay.
- `IWL_CORE_FW()` declares firmware using the core release maximum.

## Control Flow
The file is static configuration. Device matching selects `iwl_dr_mac_cfg`; transport and firmware paths then use it for queue sizing, firmware compatibility, debug register access, integrated timing, and power-latency setup.

## Dependencies
- Includes `linux/module.h`, `linux/stringify.h`, `iwl-config.h`, `iwl-prph.h`, and `fw/api/txq.h`.
- Built by the MLD path through `cfg/dr.o`.

## Integration Points
- RF-side configuration is expected to combine with this MAC config for complete PCI ID entries.
- `IWL_CORE_FW()` integrates with module firmware metadata and core-release firmware naming.
- Monitor register fields integrate with firmware dump/trace support.

## Risks
- DR is a new family with generation-specific offsets and queue limits; copying BZ/SC values without validation can break firmware/debug behavior.
- Firmware API max is core-release encoded, so mismatch with firmware naming or compatibility checks can block load.
- Integrated LTR/XTAL settings are hardware-sensitive.

## Test/Build Signals
- Build with `CONFIG_IWLMLD` should compile `cfg/dr.o`.
- Runtime signals include firmware request for the DR/PE prefix, successful Gen2 queue allocation, MQ RX operation, and usable firmware debug dump metadata.
