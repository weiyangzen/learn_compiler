# Research: sources/linux/drivers/usb/host/xhci-port.h

## Purpose

`xhci-port.h` centralizes xHCI port register bit definitions for PORTSC, PORTPMSC/PORTSPMSC, PORTLI, and PORTHLPMC fields used by xHCI hub, PCI, and ring/event code.

## Important APIs/Data Structures

- `PORT_CONNECT`, `PORT_PE`, `PORT_RESET`, `PORT_POWER`, and change bits such as `PORT_CSC`, `PORT_PEC`, `PORT_WRC`, `PORT_RC`, `PORT_PLC`, and `PORT_CEC` model PORTSC status/control flags.
- `PORT_PLS_MASK` and `XDEV_*` constants define xHCI link states.
- `DEV_*` macros decode speed bits and map to slot speed values.
- Wake and removable-device bits include `PORT_WKCONN_E`, `PORT_WKDISC_E`, `PORT_WKOC_E`, and `PORT_DEV_REMOVE`.
- USB2/USB3 LPM and link-information helpers include `PORT_U1_TIMEOUT`, `PORT_U2_TIMEOUT`, `PORT_L1S_*`, `PORT_HIRD`, `PORT_BESLD`, `PORT_LEC`, `PORT_RX_LANES`, and `PORT_TX_LANES`.
- `DUPLICATE_ENTRY`, `XHCI_L1_TIMEOUT`, `XHCI_DEFAULT_BESL`, and `XHCI_PORT_POLLING_LFPS_TIME` define common constants.

## Control Flow

The header has no functions. Control flow appears in users that read PORTSC, mask state/change bits, write neutralized values back, schedule link state transitions, or configure LPM timeouts.

## Dependencies

The file assumes common bit operations and integer types are available through including xHCI headers. It is used by code that performs MMIO reads/writes against xHCI port register blocks.

## Integration Points

`xhci-ring.c` uses link state and change bits when handling port-status events and poweroff-late U3 cleanup. Hub-management code uses these definitions for root-hub status, resets, wake policy, and LPM configuration. PCI/platform PM code also uses link state macros for suspend/shutdown workarounds.

## Risks

Port register bits include write-1-to-clear change flags and write-strobe link state fields; misuse can lose events or force wrong link states. Speed and link-state macros encode shifted values, so users must not double-shift. Several constants reflect spec timing defaults and errata-sensitive behavior.

## Test/Build Signals

Build signals are broad because many xHCI files include the definitions. Runtime signals include correct root-hub port status reporting, port reset/resume behavior, wake event handling, and LPM timeout programming.
