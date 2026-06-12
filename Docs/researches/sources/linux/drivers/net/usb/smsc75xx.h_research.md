# Research: sources/linux/drivers/net/usb/smsc75xx.h

## Purpose
Register and bitfield contract for the SMSC LAN75xx USB Gigabit Ethernet driver. The header defines the TX/RX framing words, system control/status registers, MAC registers, wake filters, PHY vendor registers, USB vendor requests, and interrupt endpoint status bits consumed by `smsc75xx.c`.

## Important APIs/Data Structures
- TX command macros: `TX_CMD_A_*`, `TX_CMD_B_*`, and `TX_MSS_MIN` describe FCS, checksum, VLAN, LSO, length, and MSS fields.
- RX command macros: `RX_CMD_A_*` and `RX_CMD_B_*` describe protocol, checksum, filter, error, FCS, VLAN, and length status.
- Device registers include `ID_REV`, `INT_STS`, `HW_CFG`, `PMT_CTL`, `LED_GPIO_CFG`, dataport registers, `BURST_CAP`, `INT_EP_CTL`, EEPROM registers, receive filter `RFE_CTL`, FIFO control, MAC control, MII access, WOL, and address-filter registers.
- PHY vendor register constants cover mode/power status, interrupt source/mask, and special speed status.
- USB vendor request IDs define the read/write register protocol used by the C file.

## Control Flow
This header has no runtime flow. Its constants parameterize driver flows in `smsc75xx.c`: bind/reset reads identity and EEPROM state, register access uses vendor request IDs, RX/TX fixups interpret command words, multicast writes use dataport hash constants, suspend/WOL uses PMT/WUCSR/WUF constants, and link reset uses PHY interrupt constants.

## Dependencies
- Depends on Linux bit macros such as `BIT` being available through including code.
- Consumed by `smsc75xx.c`; it does not declare functions or define standalone executable logic.
- Register naming and field widths encode the LAN75xx hardware programming model.

## Integration Points
- `smsc75xx_tx_fixup` and `smsc75xx_rx_fixup` rely on the command-word masks for packet framing and offload status.
- Reset and power-management paths use `HW_CFG`, `PMT_CTL`, FIFO, MAC, WUCSR, and interrupt endpoint definitions.
- Ettool EEPROM and WOL operations use `MAX_EEPROM_SIZE`, `E2P_*`, `WUF_*`, and PHY constants.
- Multicast filtering integrates through `RFE_CTL` and `DP_SEL_VHF_*` definitions.

## Risks
- Incorrect bit masks would directly corrupt hardware programming, packet length parsing, offload behavior, or WOL filter setup.
- Some similarly named interrupt bits exist in both status and interrupt-endpoint namespaces; mixing them would route or clear interrupts incorrectly.
- Constants encode hardware-specific sizes such as hash table length, EEPROM size, and wake filter count; changing them without matching silicon support would break runtime behavior.
- Duplicate or conflicting macro definitions in this subset would be compile-time or semantic risk signals.

## Test/Build Signals
- Build signal: `smsc75xx.c` must compile cleanly using these macros for register access, offload, PM, and interrupt code.
- Runtime signal: correct values are indirectly validated by successful reset, link interrupts, multicast filtering, EEPROM access, WOL wake, and RX/TX command parsing.
- Failure signal: bad constants would likely show as timeouts waiting for busy bits, invalid RX lengths, missing PHY interrupts, or failed suspend/resume wake behavior.
