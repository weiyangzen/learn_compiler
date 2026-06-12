# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/mcu.h

## Purpose
This header defines the MT7601U MCU register interface, firmware memory layout constants, command identifiers, and public MCU helper prototypes used by the driver.

## Important APIs/data structures
- Register constants include `MT_MCU_RESET_CTL`, `MT_MCU_INT_LEVEL`, and `MT_MCU_COM_REG0` through `MT_MCU_COM_REG3`.
- Firmware layout constants include `MT_MCU_IVB_SIZE`, `MT_MCU_DLM_OFFSET`, and memory-map selectors for WLAN, BBP, and RF address spaces.
- `enum mcu_cmd` enumerates firmware command IDs such as `CMD_RANDOM_WRITE`, `CMD_BURST_WRITE`, `CMD_SWITCH_CHANNEL_OP`, and `CMD_CALIBRATION_OP`.
- `enum mcu_function`, `enum mcu_power_mode`, and `enum mcu_calibrate` define command payload values.
- Exported prototypes cover MCU init/deinit, calibration, and TSSI read trigger.

## Control flow
The header itself has no executable flow. It constrains flow in `mcu.c` and `phy.c`: command builders select values from `enum mcu_cmd`, PHY calibration selects values from `enum mcu_calibrate`, and firmware upload code uses the memory-map constants to address WLAN/BBP/RF spaces through the MCU.

## Dependencies
It forward-declares `struct mt7601u_dev` and depends on standard kernel integer types through inclusion by C files. It is consumed by `mcu.c` for command transport and by `phy.c` for calibration command IDs.

## Integration points
This is the public contract between MCU transport and the rest of the MT7601U driver. Any new MCU command helper should use the enums here rather than hard-coded IDs so trace and command wrapping remain understandable.

## Risks
The command IDs are firmware ABI values; changing them breaks device communication. `INBAND_PACKET_MAX_LEN` limits packet splitting in `mcu.c`, so increasing payload structures without revisiting this constant can create invalid commands.

## Test/build signals
Build signals are primarily compile-time: all users must agree on enum names and prototypes. Runtime validation is indirect through successful firmware command responses, calibration completion, and absence of invalid command event logging.
