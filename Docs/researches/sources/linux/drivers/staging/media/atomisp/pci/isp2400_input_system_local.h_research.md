# Research: sources/linux/drivers/staging/media/atomisp/pci/isp2400_input_system_local.h

## Purpose
Defines ISP2400 input-system local configuration state, register aliases, MIPI format IDs, IRQ bit masks, and subsystem offsets.

## Important APIs/Data Structures
`target_cfg2400_s`, `channel_cfg_s`, and `input_system_cfg2400_s` aggregate source, channel, CSI buffer, multicast, multiplexer, TPG/PRBS/GPFIFO, input switch, and target configurations. The header maps receiver register names to 2400-specific definitions and defines `mipi_format_2400_t`, `rx_irq_info_t`, `MIPI_PORT_OFFSET`, and `SUB_SYSTEM_OFFSET`.

## Control Flow
No executable flow. Macros and tables translate generic code to 2400 register layout.

## Dependencies
Includes input-system, receiver, capture, acquisition, and controller definition headers.

## Integration Points
Used by ISP2400 input-system configuration and low-level receiver programming.

## Risks
Register alias errors write to the wrong receiver/backend register. The second backend offset is hard-coded, and IRQ masks depend on receiver bit definitions.

## Test/Build Signals
Build catches missing register constants. Hardware tests should verify each MIPI port, backend selection, and IRQ status/clear behavior.
