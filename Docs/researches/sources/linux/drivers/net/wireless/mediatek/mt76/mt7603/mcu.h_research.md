# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/mcu.h

## Purpose
This header defines the MT7603 MCU command and event wire format, firmware download constants, command IDs, extended command IDs, and extended event IDs.

## Important APIs/Data Structures
- `struct mt7603_mcu_txd` is the packed transmit command header used by host-to-MCU messages.
- `struct mt7603_mcu_rxd` is the receive event/response header parsed from MCU SKBs.
- `MCU_PKT_ID`, `MCU_PORT_QUEUE`, `MCU_PORT_QUEUE_FW`, and `MCU_FIRMWARE_ADDRESS` define packet tagging and download routing.
- `MCU_Q_*` values encode set/query mode.
- `MCU_CMD_*`, `MCU_EXT_CMD_*`, and `MCU_EXT_EVENT_*` enumerate firmware commands and responses used by the driver.

## Control Flow
There is no executable flow. `mcu.c` fills `mt7603_mcu_txd`, selects command IDs from these enums, and checks `mt7603_mcu_rxd.seq` for response matching. Firmware download and runtime channel/power/EEPROM commands all depend on these constants.

## Dependencies
The header depends on fixed-width kernel integer types and endian annotations through includers. It must match the MT7603 ROM/firmware MCU ABI.

## Integration Points
`mt7603/mcu.c` is the direct consumer. `dma.c` routes `PKT_TYPE_RX_EVENT` SKBs into common MCU response handling, where the response layout defined here is parsed by the MT7603 MCU ops.

## Risks
Incorrect packing, alignment, command numbers, or queue IDs can prevent firmware boot or cause silent command misinterpretation. Adding commands requires confirming whether they are base commands, extended commands, or extended events.

## Test/Build Signals
Runtime signals include firmware download over `MCU_CMD_FW_SCATTER`, acknowledged extended commands such as efuse buffer mode and channel switch, and no sequence mismatch loops or MCU timeout logs.
